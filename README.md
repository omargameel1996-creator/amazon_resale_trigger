# amazon_resale_trigger
import os
import json
import time
import re
import html
import math
import random
import threading
from urllib.parse import quote_plus
from concurrent.futures import ThreadPoolExecutor, as_completed
import requests
from requests.adapters import HTTPAdapter
from bs4 import BeautifulSoup

# ================= عدّل بياناتك هنا فقط =================
BOT_TOKEN = "9288486416:AAFLrEgvH396t5EwZlzfiObYa9OL4xkHG3E"
CHAT_ID = "6817059045"

# مفتاح Google Gemini / Vertex AI الخاص بك (مُفعّل)
GEMINI_API_KEY = "AQ.Ab8RN6Ic2M-KmHHyjVGvw7zB3Y6Zzfiolv3C2cPHbQxSPGWSiQ"

# 1. وضع الاتصال المباشر الذكي من موبايلك (مجاني تماماً)
USE_DIRECT_FIRST = True

# 2. قائمة المفاتيح الاحتياطية لتخطي الكابتشا (امسح علامة # من أمام السطر المفعّل)
BACKUP_APIS = [
     ("scraperapi", "955bdb50966cba096bacb29fe498958b"),
    # ("scrapedo", "ضع_مفتاح_scrapedo_هنا"),
]
# =======================================================

SEEN_FILE = "amazon_resale_all_v26.json"
LEGACY_FILES = [
    "amazon_resale_gemini_v25.json",
    "amazon_resale_stealth_v24.json",
    "amazon_resale_stealth_v23.json",
    "amazon_resale_stealth_v22.json"
]

RESTOCK_CYCLES = 50
MAX_CONCURRENT_WORKERS = 3
MAX_HIDDEN_PRICE_LOOKUPS = 2
DIRECT_SESSION_REFRESH_LIMIT = 24

try:
    import lxml  # noqa: F401
    BS_PARSER = "lxml"
except ImportError:
    BS_PARSER = "html.parser"

USE_CFFI = False
try:
    from curl_cffi import requests as cffi_requests
    USE_CFFI = True
except ImportError:
    cffi_requests = None

MOBILE_USER_AGENTS = [
    "Mozilla/5.0 (Linux; Android 15; SM-S938B) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Mobile Safari/537.36",
    "Mozilla/5.0 (Linux; Android 14; Pixel 8 Pro) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/130.0.0.0 Mobile Safari/537.36",
    "Mozilla/5.0 (Linux; Android 14; SM-S928B) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Mobile Safari/537.36",
    "Mozilla/5.0 (Linux; Android 15; 24129PN74G) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Mobile Safari/537.36",
]

BROWSER_HEADERS = {
    "Accept": "text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8",
    "Accept-Language": "en-EG,en;q=0.9,ar-EG;q=0.8",
    "Accept-Encoding": "gzip, deflate, br",
    "Sec-Ch-Ua": '"Chromium";v="131", "Not_A Brand";v="24"',
    "Sec-Ch-Ua-Mobile": "?1",
    "Sec-Ch-Ua-Platform": '"Android"',
    "Sec-Fetch-Dest": "document",
    "Sec-Fetch-Mode": "navigate",
    "Sec-Fetch-Site": "same-origin",
    "Sec-Fetch-User": "?1",
    "Upgrade-Insecure-Requests": "1",
    "Referer": "https://www.amazon.eg/"
}

def create_direct_session():
    if USE_CFFI:
        try:
            s = cffi_requests.Session(impersonate="chrome124")
            s.cookies.set("i18n-prefs", "EGP", domain=".amazon.eg")
            s.cookies.set("lc-acbeg", "en_AE", domain=".amazon.eg")
            return s
        except Exception:
            pass
    s = requests.Session()
    adapter = HTTPAdapter(pool_connections=4, pool_maxsize=4, max_retries=1)
    s.mount("https://", adapter)
    s.cookies.set("i18n-prefs", "EGP", domain=".amazon.eg")
    s.cookies.set("lc-acbeg", "en_AE", domain=".amazon.eg")
    return s

DIRECT_SESSION = create_direct_session()
DIRECT_WARMED_UP = False
DIRECT_REQ_COUNTER = 0
CURRENT_UA = random.choice(MOBILE_USER_AGENTS)

PROXY_SESSION = requests.Session()
PROXY_ADAPTER = HTTPAdapter(pool_connections=6, pool_maxsize=6, max_retries=1)
PROXY_SESSION.mount("https://", PROXY_ADAPTER)

TG_SESSION = requests.Session()
TG_ADAPTER = HTTPAdapter(pool_connections=4, pool_maxsize=4, max_retries=1)
TG_SESSION.mount("https://", TG_ADAPTER)

AI_SESSION = requests.Session()
AI_ADAPTER = HTTPAdapter(pool_connections=4, pool_maxsize=4, max_retries=1)
AI_SESSION.mount("https://", AI_ADAPTER)

# الواجهة الثابتة في كل جولة: أحدث ما نزل في مستودع أمازون ريسيل بالكامل
NEWEST_WAREHOUSE_FEED = (
    "مستودع ريسيل - الأحدث نزولاً",
    "https://www.amazon.eg/s?i=warehouse-deals&s=date-desc-rank",
    True,
    False
)

# الواجهات المتناوبة لتغطية كل المستودع + أحدث عروض الأقسام الرئيسية
ROTATING_FEEDS = [
    ("مستودع ريسيل - المميز (ص1)", "https://www.amazon.eg/s?i=warehouse-deals", True, False),
    ("موبايلات ريسيل - الأحدث", "https://www.amazon.eg/s?i=wireless&rh=p_6%3AA1ZVRGNO5AYLOV%2Cp_n_condition-type%3A28071525031&s=date-desc-rank", False, True),
    ("لابتوب وكمبيوتر ريسيل - الأحدث", "https://www.amazon.eg/s?i=computers&rh=p_6%3AA1ZVRGNO5AYLOV%2Cp_n_condition-type%3A28071525031&s=date-desc-rank", False, True),
    ("إلكترونيات وكاميرات ريسيل - الأحدث", "https://www.amazon.eg/s?i=electronics&rh=p_6%3AA1ZVRGNO5AYLOV%2Cp_n_condition-type%3A28071525031&s=date-desc-rank", False, True),
    ("أجهزة منزلية ريسيل - الأحدث", "https://www.amazon.eg/s?i=kitchen&rh=p_6%3AA1ZVRGNO5AYLOV%2Cp_n_condition-type%3A28071525031&s=date-desc-rank", False, True),
    ("مستودع ريسيل - الأقل سعراً", "https://www.amazon.eg/s?i=warehouse-deals&s=price-asc-rank", False, False),
    ("مستودع ريسيل - الأكثر رواجاً", "https://www.amazon.eg/s?i=warehouse-deals&s=exact-aware-popularity-rank", False, False),
]

PRIORITY_KEYWORDS = [
    ("📱 موبايلات وتابلت", 1, True, [
        "iphone", "samsung", "galaxy", "xiaomi", "redmi", "poco", "realme", "oppo",
        "vivo", "honor", "huawei", "infinix", "tecno", "pixel", "oneplus", "ipad",
        "tablet", "smartphone", "mobile phone", "nokia", "motorola", "nothing phone"
    ], [
        "موبايل", "هاتف", "تليفون", "سامسونج", "ايفون", "آيفون", "شاومي",
        "ريدمي", "ريلمي", "اوبو", "هونر", "هواوي", "ايباد", "تابلت", "انفينكس", "تكنو"
    ]),
    ("💻 لابتوب وكمبيوتر", 1, True, [
        "macbook", "laptop", "notebook", "lenovo", "dell", "hp", "asus", "acer",
        "msi", "thinkpad", "ideapad", "vivobook", "zenbook", "legion", "victus",
        "pavilion", "inspiron", "monitor", "printer", "scanner", "epson", "brother",
        "gpu", "rtx", "gtx", "mini pc", "imac"
    ], [
        "لابتوب", "لاب توب", "كمبيوتر", "شاشة كمبيوتر", "طابعة", "برنتر", "سكانر", "ماك بوك"
    ]),
    ("🏠 أجهزة منزلية وكهربائية", 1, True, [
        "delonghi", "nespresso", "espresso", "coffee maker", "coffee machine",
        "air fryer", "airfryer", "deep fryer", "microwave", "vacuum", "roborock",
        "dyson", "bissell", "karcher", "blender", "hand blender", "stand mixer",
        "food processor", "chopper", "juicer", "washing machine", "washer", "dryer",
        "refrigerator", "fridge", "freezer", "dishwasher", "electric oven",
        "air conditioner", "water dispenser", "water heater", "kenwood", "moulinex",
        "braun", "philips", "tornado", "beko", "bosch", "sokany", "black+decker",
        "tefal", "ariston", "zanussi", "sharp", "toshiba", "kiriazi", "kettle",
        "steam iron", "heater", "stand fan", "waffle maker", "toaster", "meat grinder"
    ], [
        "ماكينة قهوة", "اسبريسو", "إسبريسو", "قلاية", "اير فراير", "ميكروويف",
        "مكنسة", "خلاط", "هاند بلندر", "عجان", "غسالة", "ثلاجة", "ديب فريزر", "تكييف",
        "سخان", "مبرد مياه", "فرن كهربائي", "كاتل", "غلاية", "مكواة", "دفاية", "مروحة", "محضر طعام", "كبة"
    ]),
    ("📷🎧 إلكترونيات وكاميرات وصوتيات", 2, False, [
        "camera", "dslr", "mirrorless", "canon", "nikon", "fujifilm", "gopro",
        "dji", "instax", "gimbal", "lens", "osmo", "sony", "smart tv", "oled", "qled",
        "television", "playstation", "ps5", "ps4", "xbox", "nintendo", "switch",
        "airpods", "earbuds", "headphone", "headphones", "headset", "smartwatch",
        "apple watch", "galaxy watch", "speaker", "soundbar", "jbl", "bose",
        "marshall", "anker", "soundcore", "baseus", "ugreen", "power bank", "charger",
        "razer", "microphone", "hyperx", "elgato", "rode", "boya", "keyboard",
        "mouse", "logitech", "corsair", "ssd", "nvme", "hard drive", "router", "projector"
    ], [
        "كاميرا", "كانون", "نيكون", "جو برو", "عدسة", "جيمبل", "تلفزيون", "بلايستيشن",
        "اكس بوكس", "سماعة", "سماعات", "ايربودز", "ساعة ذكية", "باور بانك", "شاحن",
        "مايك", "ميكروفون", "كيبورد", "ماوس", "راوتر", "هارد", "بروجيكتور"
    ])
]

COMPILED_FALLBACK = []
for cat_name, prio_rank, is_high_ticket, en_words, ar_words in PRIORITY_KEYWORDS:
    en_pat = re.compile(r"\b(?:" + "|".join(re.escape(w) for w in en_words) + r")\b", re.IGNORECASE)
    ar_pat = re.compile(r"(?:^|[\s\-_/،.(])(?:ال|و|ب|ل)?" + r"(?:" + "|".join(re.escape(w) for w in ar_words) + r")", re.IGNORECASE)
    COMPILED_FALLBACK.append((cat_name, prio_rank, is_high_ticket, en_pat, ar_pat))

BAD_CONTEXT_WORDS = (
    "توصيل", "شحن", "مجاني", "فوق", "أكثر من", "delivery", "shipping",
    "over", "قسط", "شهرياً", "شهريا", "installment", "month", "interest", "import"
)

AR_TRANS = str.maketrans("٠١٢٣٤٥٦٧٨٩٫٬", "0123456789.,")

STATE_LOCK = threading.Lock()
DIRECT_COOLDOWN_UNTIL = 0
EXHAUSTED_KEYS = set()
API_ROTATE_IDX = 0
LAST_API_ERROR = ""
GEMINI_COOLDOWN_UNTIL = 0
WORKING_GEMINI_ENDPOINT = None

def has_gemini_key():
    k = str(GEMINI_API_KEY).strip()
    return bool(k and "ضع_مفتاح" not in k and len(k) > 20)

def get_gemini_candidate_urls(api_key):
    models = [
        "gemini-3.5-flash-lite",
        "gemini-3.8-flash",
        "gemini-3.6-flash",
        "gemini-3.1-flash-lite",
        "gemini-3-flash-preview"
    ]
    urls = []
    for m in models:
        urls.append((f"GoogleAI-{m}", f"https://generativelanguage.googleapis.com/v1beta/models/{m}:generateContent?key={api_key}"))
        urls.append((f"Vertex-{m}", f"https://aiplatform.googleapis.com/v1/publishers/google/models/{m}:generateContent?key={api_key}"))
    return urls

def discover_active_flash_urls(api_key):
    discovered = []
    for base in (
        f"https://generativelanguage.googleapis.com/v1beta/models?key={api_key}",
        f"https://aiplatform.googleapis.com/v1/publishers/google/models?key={api_key}"
    ):
        try:
            r = AI_SESSION.get(base, timeout=10)
            if r.status_code == 200:
                for m in r.json().get("models", []):
                    name = m.get("name", "")
                    methods = m.get("supportedGenerationMethods", [])
                    low = name.lower()
                    if "flash" in low and "generateContent" in methods:
                        if not any(x in low for x in ("2.5", "2.0", "1.5", "tts", "image", "live")):
                            short = name.split("/")[-1]
                            if "aiplatform" in base:
                                discovered.append((f"Auto-{short}", f"https://aiplatform.googleapis.com/v1/publishers/google/models/{short}:generateContent?key={api_key}"))
                            else:
                                discovered.append((f"Auto-{short}", f"https://generativelanguage.googleapis.com/v1beta/models/{short}:generateContent?key={api_key}"))
        except Exception:
            continue
    return discovered

def test_gemini_connection():
    global WORKING_GEMINI_ENDPOINT
    if not has_gemini_key():
        return False, "لم يتم إدخال مفتاح Gemini"

    api_key = str(GEMINI_API_KEY).strip()
    test_body = {
        "contents": [{"role": "user", "parts": [{"text": "Reply with OK"}]}],
        "generationConfig": {"maxOutputTokens": 5}
    }
    last_err = ""
    candidates = get_gemini_candidate_urls(api_key)

    for label, url in candidates:
        try:
            r = AI_SESSION.post(url, json=test_body, timeout=12)
            if r.status_code == 200:
                WORKING_GEMINI_ENDPOINT = (label, url)
                return True, f"متصل بنجاح ({label})"
            else:
                err_msg = ""
                try:
                    err_msg = r.json().get("error", {}).get("message", "")[:70]
                except Exception:
                    pass
                last_err = f"HTTP {r.status_code} ({err_msg})"
        except Exception as e:
            last_err = str(e)[:60]

    for label, url in discover_active_flash_urls(api_key):
        try:
            r = AI_SESSION.post(url, json=test_body, timeout=12)
            if r.status_code == 200:
                WORKING_GEMINI_ENDPOINT = (label, url)
                return True, f"متصل بنجاح ({label})"
        except Exception:
            continue

    return False, f"تعذر الاتصال ({last_err}) — يعمل بالفلتر الاحتياطي"

def parse_configured_apis():
    valid = []
    for item in BACKUP_APIS:
        if isinstance(item, (tuple, list)) and len(item) >= 2:
            prov = re.sub(r"[^a-z]", "", str(item[0]).lower())
            key = str(item[1]).strip()
            if key and "ضع_مفتاح" not in key:
                valid.append((prov, key))
        elif isinstance(item, str):
            key = item.strip()
            if key and "ضع_مفتاح" not in key:
                prov = "scraperapi" if len(key) == 32 else "scrapedo"
                valid.append((prov, key))
    return valid

CLEAN_BACKUP_APIS = parse_configured_apis()

def has_active_backup_apis():
    for prov, key in CLEAN_BACKUP_APIS:
        if key not in EXHAUSTED_KEYS:
            return True
    return False

def is_direct_mode_available():
    with STATE_LOCK:
        return USE_DIRECT_FIRST and (time.time() >= DIRECT_COOLDOWN_UNTIL)

def get_remaining_cooldown():
    with STATE_LOCK:
        return max(0, int(DIRECT_COOLDOWN_UNTIL - time.time()))

def warm_up_direct_session(force_reset=False):
    global DIRECT_WARMED_UP, DIRECT_SESSION, DIRECT_REQ_COUNTER, CURRENT_UA
    try:
        if force_reset or not DIRECT_WARMED_UP:
            DIRECT_SESSION = create_direct_session()
            DIRECT_REQ_COUNTER = 0
            CURRENT_UA = random.choice(MOBILE_USER_AGENTS)
            headers = dict(BROWSER_HEADERS)
            headers["User-Agent"] = CURRENT_UA
            res = DIRECT_SESSION.get("https://www.amazon.eg/", headers=headers, timeout=20)
            if res.status_code == 200 and "amazon" in res.text.lower():
                DIRECT_WARMED_UP = True
                time.sleep(random.uniform(1.2, 2.2))
                return True
    except Exception:
        pass
    return False

def is_valid_amazon_html(text):
    if not text or len(text) < 2000:
        return False
    low = text.lower()
    if "validatecaptcha" in low or "opfcaptcha" in low or "type the characters you see in this image" in low:
        return False
    return ("s-search-result" in low) or ("s-result-item" in low) or ("dp_aod" in low) or ("producttitle" in low)

def call_backup_provider(prov, api_key, target_url):
    enc_url = quote_plus(target_url)
    if prov == "scrapedo":
        return PROXY_SESSION.get(f"https://api.scrape.do/?token={api_key}&url={enc_url}", timeout=(10, 35))
    elif prov == "scraperapi":
        res = PROXY_SESSION.get(f"https://api.scraperapi.com/?api_key={api_key}&url={enc_url}&country_code=eg", timeout=(10, 35))
        if res.status_code == 400:
            res = PROXY_SESSION.get(f"https://api.scraperapi.com/?api_key={api_key}&url={enc_url}", timeout=(10, 35))
        return res
    elif prov == "scrapingbee":
        return PROXY_SESSION.get(f"https://app.scrapingbee.com/api/v1/?api_key={api_key}&url={enc_url}&render_js=false", timeout=(10, 35))
    elif prov == "zenrows":
        return PROXY_SESSION.get(f"https://api.zenrows.com/v1/?apikey={api_key}&url={enc_url}", timeout=(10, 35))
    elif prov == "webscrapingai":
        return PROXY_SESSION.get(f"https://api.webscraping.ai/html?api_key={api_key}&url={enc_url}", timeout=(10, 35))
    return None

def fetch_html_smart(target_url):
    global DIRECT_COOLDOWN_UNTIL, API_ROTATE_IDX, DIRECT_WARMED_UP, DIRECT_REQ_COUNTER, LAST_API_ERROR

    if is_direct_mode_available():
        try:
            if not DIRECT_WARMED_UP or DIRECT_REQ_COUNTER >= DIRECT_SESSION_REFRESH_LIMIT:
                warm_up_direct_session(force_reset=True)

            headers = dict(BROWSER_HEADERS)
            headers["User-Agent"] = CURRENT_UA
            res = DIRECT_SESSION.get(target_url, headers=headers, timeout=25)
            DIRECT_REQ_COUNTER += 1

            if res.status_code == 200 and is_valid_amazon_html(res.text):
                return "DIRECT_OK", res.text
            else:
                DIRECT_WARMED_UP = False
                DIRECT_REQ_COUNTER = 0
                with STATE_LOCK:
                    DIRECT_COOLDOWN_UNTIL = time.time() + 150
        except Exception:
            DIRECT_WARMED_UP = False
            DIRECT_REQ_COUNTER = 0
            with STATE_LOCK:
                DIRECT_COOLDOWN_UNTIL = time.time() + 120

    if not has_active_backup_apis():
        return "NO_BACKUP_AVAILABLE", None

    total_apis = len(CLEAN_BACKUP_APIS)
    for _ in range(total_apis):
        with STATE_LOCK:
            idx = API_ROTATE_IDX % total_apis
            API_ROTATE_IDX += 1
            prov, api_key = CLEAN_BACKUP_APIS[idx]
            if api_key in EXHAUSTED_KEYS:
                continue

        try:
            res = call_backup_provider(prov, api_key, target_url)
            if res is None:
                LAST_API_ERROR = f"اسم مزود غير معروف: {prov}"
                continue

            if res.status_code in (401, 402, 403):
                with STATE_LOCK:
                    EXHAUSTED_KEYS.add(api_key)
                LAST_API_ERROR = f"{prov} انتهى رصيده أو المفتاح خطأ (HTTP {res.status_code})"
                print(f"⚠️ {LAST_API_ERROR}")
                continue

            if res.status_code != 200:
                LAST_API_ERROR = f"{prov} رجّع خطأ HTTP {res.status_code}"
                print(f"⚠️ {LAST_API_ERROR}")
                continue

            if is_valid_amazon_html(res.text):
                return f"API_{prov.upper()}", res.text
            else:
                LAST_API_ERROR = f"{prov} رجّع صفحة كابتشا أو غير مكتملة"
                print(f"⚠️ {LAST_API_ERROR}")
        except Exception as e:
            LAST_API_ERROR = f"{prov} خطأ اتصال: {e}"
            continue

    return "BACKUP_FAILED", None

def fallback_classify_all(title):
    """يصنّف كل المنتجات بدون رفض أي شيء: الأولوية للأجهزة والباقي مستودع عام"""
    for cat_name, prio_rank, is_high_ticket, en_pat, ar_pat in COMPILED_FALLBACK:
        if en_pat.search(title) or ar_pat.search(title):
            return {
                "category": cat_name,
                "prio_rank": prio_rank,
                "is_high_ticket": is_high_ticket,
                "is_glitch": False,
                "est_market_egp": 0,
                "ai_note": ""
            }
    return {
        "category": "📦 مستودع أمازون ريسيل",
        "prio_rank": 3,
        "is_high_ticket": False,
        "is_glitch": False,
        "est_market_egp": 0,
        "ai_note": ""
    }

def enrich_candidates_with_gemini(candidates):
    """
    يقبل كل المنتجات الجديدة في أمازون ريسيل، ويستخدم Gemini 3 لتصنيف القسم بدقة،
    تقدير سعر السوق المصري، وكشف غلطات التسعير في أي منتج.
    """
    global GEMINI_COOLDOWN_UNTIL, WORKING_GEMINI_ENDPOINT
    if not candidates:
        return []

    if not has_gemini_key() or time.time() < GEMINI_COOLDOWN_UNTIL or WORKING_GEMINI_ENDPOINT is None:
        for c in candidates:
            c.update(fallback_classify_all(c["title"]))
        return candidates

    payload_items = [
        {"asin": c["asin"], "title": c["title"][:130], "egp_price": c["price"]}
        for c in candidates[:25]
    ]

    prompt = (
        "أنت خبير تسعير في السوق المصري (Amazon.eg Warehouse/Resale).\n"
        "المستخدم يريد استلام جميع المنتجات الجديدة التي تنزل في مستودع أمازون المستعمل بدون استثناء، مع ترتيبها وتقييم أسعارها.\n"
        "لكل منتج في القائمة التالية، أعد عنصراً في مصفوفة JSON:\n"
        "1. category: اختر أنسب قسم من: '📱 موبايلات وتابلت'، '💻 لابتوب وكمبيوتر'، '🏠 أجهزة منزلية وكهربائية'، '📷🎧 إلكترونيات وكاميرات'، '⌚ ساعات وإكسسوارات'، '👟 ملابس وأحذية'، '🛠️ أدوات ومستلزمات منزل'، أو '📦 مستودع عام'.\n"
        "2. prio_rank: اجعله 1 للموبايلات واللابتوب والأجهزة المنزلية والكاميرات والشاشات، و 2 لباقي الإلكترونيات والإكسسوارات، و 3 لباقي المنتجات (ملابس، أدوات، إلخ).\n"
        "3. is_high_ticket: true فقط إذا كان جهازاً رئيسياً (موبايل، تابلت، لابتوب، شاشة، كاميرا، بلايستيشن، أو جهاز منزلي كهربائي كبير).\n"
        "4. is_glitch: true إذا كان السعر (egp_price) رخيصاً جداً بشكل غير طبيعي مقارنة بسعره في مصر (توفير 45% فأكثر عن سعر السوق المصري).\n"
        "5. est_market_egp: السعر التقريبي للمنتج جديداً في مصر بالجنيه (رقم صحيح).\n"
        "6. ai_note: تعليق مصري مختصر جداً (5 كلمات بحد أقصى) يوضح هل السعر لقطة أم عادي.\n\n"
        "أعد JSON Array فقط بهذا الشكل:\n"
        '[{"asin":"...","category":"...","prio_rank":1,"is_high_ticket":true,"is_glitch":false,"est_market_egp":0,"ai_note":"..."}]\n\n'
        f"المنتجات:\n{json.dumps(payload_items, ensure_ascii=False)}"
    )

    label, url = WORKING_GEMINI_ENDPOINT
    body = {
        "contents": [{"role": "user", "parts": [{"text": prompt}]}],
        "generationConfig": {
            "temperature": 0.1,
            "responseMimeType": "application/json"
        }
    }
    ai_map = {}

    try:
        res = AI_SESSION.post(url, json=body, timeout=18)
        if res.status_code == 429:
            GEMINI_COOLDOWN_UNTIL = time.time() + 60
        elif res.status_code == 200:
            data = res.json()
            raw_text = data["candidates"][0]["content"]["parts"][0]["text"].strip()
            raw_text = re.sub(r"^```(?:json)?\s*|\s*```$", "", raw_text)
            parsed_list = json.loads(raw_text)
            if isinstance(parsed_list, list):
                ai_map = {str(x.get("asin", "")).strip(): x for x in parsed_list if isinstance(x, dict)}
    except Exception:
        pass

    for c in candidates:
        verdict = ai_map.get(c["asin"])
        if verdict:
            c["category"] = str(verdict.get("category", "📦 مستودع أمازون ريسيل"))
            c["prio_rank"] = int(verdict.get("prio_rank", 3))
            c["is_high_ticket"] = bool(verdict.get("is_high_ticket", False))
            c["is_glitch"] = bool(verdict.get("is_glitch", False))
            try:
                c["est_market_egp"] = float(verdict.get("est_market_egp", 0) or 0)
            except (ValueError, TypeError):
                c["est_market_egp"] = 0
            c["ai_note"] = str(verdict.get("ai_note", "")).strip()
        else:
            c.update(fallback_classify_all(c["title"]))

    return candidates

def load_seen():
    target = None
    if os.path.exists(SEEN_FILE):
        target = SEEN_FILE
    else:
        for legacy in LEGACY_FILES:
            if os.path.exists(legacy):
                target = legacy
                break
    if not target:
        return {}

    try:
        with open(target, "r", encoding="utf-8") as f:
            raw = json.load(f)
            normalized = {}
            now_ts = int(time.time())
            for k, v in raw.items():
                if isinstance(v, dict):
                    p = float(v.get("price", 0))
                    if p > 250000:
                        p = p / 100.0
                    min_p = float(v.get("min_price", p)) if p > 0 else 0
                    if min_p > 250000:
                        min_p = min_p / 100.0
                    max_p = float(v.get("max_price", p))
                    if max_p > 250000:
                        max_p = max_p / 100.0
                    normalized[k] = {
                        "price": p,
                        "min_price": min_p,
                        "max_price": max_p,
                        "cycle": int(v.get("cycle", 0)),
                        "ts": int(v.get("ts", now_ts))
                    }
                else:
                    p = float(v)
                    normalized[k] = {
                        "price": p,
                        "min_price": p if p > 0 else 0,
                        "max_price": p,
                        "cycle": 0,
                        "ts": now_ts
                    }
            return normalized
    except Exception:
        return {}

def save_seen(data):
    if len(data) > 8000:
        cutoff = int(time.time()) - (21 * 86400)
        data = {k: v for k, v in data.items() if v.get("ts", 0) >= cutoff}
    tmp_file = f"{SEEN_FILE}.tmp"
    try:
        with open(tmp_file, "w", encoding="utf-8") as f:
            json.dump(data, f, ensure_ascii=False)
        os.replace(tmp_file, SEEN_FILE)
    except Exception:
        with open(SEEN_FILE, "w", encoding="utf-8") as f:
            json.dump(data, f, ensure_ascii=False)

def parse_egp_price(text, require_currency=True):
    if not text:
        return None
    if "$" in text or "USD" in text or "SAR" in text or "AED" in text or "EUR" in text:
        return None
    if require_currency and not any(c in text for c in ("EGP", "ج.م", "جنيه")):
        return None

    norm = text.translate(AR_TRANS)
    nums = re.findall(r"\d[\d,.]*\d|\d+", norm)
    if not nums:
        return None

    raw_num = nums[0].strip(".,")
    if not raw_num:
        return None

    try:
        if "." in raw_num and "," in raw_num:
            if raw_num.rfind(".") > raw_num.rfind(","):
                clean = raw_num.replace(",", "")
            else:
                clean = raw_num.replace(".", "").replace(",", ".")
        elif "," in raw_num:
            parts = raw_num.split(",")
            if len(parts[-1]) == 2:
                clean = "".join(parts[:-1]) + "." + parts[-1]
            else:
                clean = "".join(parts)
        else:
            clean = raw_num

        val = float(clean)
        return val if val > 0 else None
    except ValueError:
        return None

def is_sponsored(item):
    if item.select_one(".puis-sponsored-label-text, .s-sponsored-label-info-icon, .AdHolder"):
        return True
    return "AdHolder" in " ".join(item.get("class", []))

def get_balanced_delay(new_items_found, used_direct):
    egypt_hour = (time.gmtime().tm_hour + 2) % 24
    if 2 <= egypt_hour < 8:
        return 120
    if new_items_found > 0:
        return 10
    return random.randint(18, 25) if used_direct else 20

def notify_system(text):
    try:
        r = TG_SESSION.post(
            f"https://api.telegram.org/bot{BOT_TOKEN}/sendMessage",
            json={"chat_id": CHAT_ID, "text": text, "parse_mode": "HTML"},
            timeout=10
        )
        return r.status_code == 200
    except Exception:
        return False

def tg_post_with_retry(endpoint, payload):
    url = f"https://api.telegram.org/bot{BOT_TOKEN}/{endpoint}"
    for _ in range(2):
        try:
            r = TG_SESSION.post(url, json=payload, timeout=10)
            if r.status_code == 200:
                return True
            if r.status_code == 429:
                retry_sec = 3
                try:
                    retry_sec = int(r.json().get("parameters", {}).get("retry_after", 3)) + 1
                except Exception:
                    pass
                time.sleep(min(retry_sec, 15))
                continue
            return False
        except Exception:
            time.sleep(0.5)
    return False

def send_alert(entry, discount, is_new_ref, alert_type="new"):
    asin = entry["asin"]
    title = entry["title"]
    price = entry["price"]
    old_price = entry.get("old_price")
    cat_label = entry.get("category", "📦 مستودع أمازون ريسيل")
    source_name = entry.get("source_name", "أمازون ريسيل")
    prio_rank = entry.get("prio_rank", 3)
    is_high_ticket = entry.get("is_high_ticket", False)
    ai_glitch = entry.get("is_glitch", False)
    est_market = entry.get("est_market_egp", 0)
    ai_note = entry.get("ai_note", "")

    direct_resale_url = f"https://www.amazon.eg/dp/{asin}?aod=1&m=A1ZVRGNO5AYLOV"
    cart_url = f"https://www.amazon.eg/gp/aws/cart/add.html?ASIN.1={asin}&Quantity.1=1"

    is_glitch = ai_glitch or (is_high_ticket and price <= 2500) or (discount >= 50)

    if is_glitch:
        disc_part = f" — خصم {discount}%" if discount > 0 else " — لقطة رخيصة جداً!"
        head = f"🚨🚨 <b>غلطة تسعير / لقطة{disc_part}</b>"
    elif alert_type == "all_time_low":
        disc_part = f" (خصم {discount}%)" if discount > 0 else ""
        head = f"🏆📉 <b>أقل سعر تاريخي مسجل{disc_part}</b>"
    elif alert_type == "restock":
        head = "🔄⚡ <b>عاد للتوفر الآن في أمازون ريسيل</b>"
    elif alert_type == "drop":
        disc_part = f" — خصم {discount}%" if discount > 0 else ""
        head = f"📉 <b>هبوط سعر أمازون ريسيل{disc_part}</b>"
    elif prio_rank == 1:
        head = f"⚡ <b>نزل الآن ({cat_label})</b>"
    elif prio_rank == 2:
        head = f"🔌 <b>نزل الآن ({cat_label})</b>"
    else:
        head = "🆕 <b>منتج جديد نزل في أمازون ريسيل</b>"

    raw_short = title[:100].strip() + "..." if len(title) > 103 else title
    safe_title = html.escape(raw_short)
    safe_source = html.escape(source_name)

    lines = [
        head,
        "",
        f"<b>{safe_title}</b>",
        f"📂 القسم: <b>{cat_label}</b>",
        f"📡 المصدر: <b>{safe_source}</b>",
        "",
        f"💵 <b>سعر أمازون ريسيل: {price:,.2f} ج.م</b>"
    ]
    if old_price and old_price > price:
        ref_label = "سعر الجديد" if is_new_ref else "كان مسجلاً بـ"
        lines.append(f"❌ {ref_label}: <s>{old_price:,.2f} ج.م</s>")
        lines.append(f"💰 وفّرت: <b>{(old_price - price):,.2f} ج.م ({discount}%)</b>")
    elif est_market and est_market > price * 1.15:
        est_disc = round(((est_market - price) / est_market) * 100)
        lines.append(f"📊 سعره في السوق المصري: ~<b>{est_market:,.0f} ج.م</b> (توفير ~{est_disc}%)")

    if ai_note:
        lines.append(f"🤖 رأي AI: <b>{html.escape(ai_note)}</b>")

    lines.append("")
    lines.append(f"🔗 <b>لينك الشراء المباشر:</b>\n{direct_resale_url}")

    caption = "\n".join(lines)
    kb = {
        "inline_keyboard": [
            [{"text": "🛒 ادخل هاته على طول (عرض المستعمل)", "url": direct_resale_url}],
            [{"text": "⚡ أضف للسلة فوراً", "url": cart_url}]
        ]
    }

    img_url = entry.get("img")
    if img_url:
        sent_photo = tg_post_with_retry("sendPhoto", {
            "chat_id": CHAT_ID,
            "photo": img_url,
            "caption": caption,
            "parse_mode": "HTML",
            "reply_markup": kb
        })
        if sent_photo:
            time.sleep(0.2)
            return

    tg_post_with_retry("sendMessage", {
        "chat_id": CHAT_ID,
        "text": caption,
        "parse_mode": "HTML",
        "reply_markup": kb
    })
    time.sleep(0.2)

def extract_card_prices(item, strict_used_only=False):
    price_block = item.select_one('[data-cy="price-recipe"]') or item.select_one('.s-price-instructions-style') or item

    strike_price = None
    strike_el = price_block.select_one('.a-price.a-text-price .a-offscreen')
    if strike_el:
        strike_price = parse_egp_price(strike_el.get_text(strip=True), require_currency=True)

    main_price = None
    for ap in price_block.select('.a-price'):
        if 'a-text-price' in ap.get('class', []):
            continue
        parent_txt = ap.parent.get_text(" ", strip=True).lower() if ap.parent else ""
        if any(bad in parent_txt for bad in BAD_CONTEXT_WORDS):
            continue

        off = ap.select_one('.a-offscreen')
        if off:
            p = parse_egp_price(off.get_text(strip=True), require_currency=True)
            if p:
                main_price = p
                break

        full_ap = ap.get_text(" ", strip=True)
        if any(c in full_ap for c in ("EGP", "ج.م", "جنيه")):
            whole = ap.select_one('.a-price-whole')
            frac = ap.select_one('.a-price-fraction')
            if whole:
                w_txt = re.sub(r"[^\d]", "", whole.get_text(strip=True).translate(AR_TRANS))
                f_txt = re.sub(r"[^\d]", "", frac.get_text(strip=True).translate(AR_TRANS)) if frac else "00"
                if w_txt:
                    p = parse_egp_price(f"{w_txt}.{f_txt}", require_currency=False)
                    if p:
                        main_price = p
                        break

    used_price = None
    sec_blocks = item.select('[data-cy="secondary-offer-recipe"], div.a-row.a-size-base.a-color-secondary, div.a-row')
    for blk in sec_blocks:
        b_txt = blk.get_text(" ", strip=True)
        if len(b_txt) > 180:
            continue
        b_low = b_txt.lower()
        if ("used" in b_low or "مستعمل" in b_low) and not any(bad in b_low for bad in BAD_CONTEXT_WORDS):
            sec_candidates = []
            for ap in blk.select('.a-price'):
                if 'a-text-price' in ap.get('class', []):
                    continue
                off = ap.select_one('.a-offscreen')
                if off:
                    p = parse_egp_price(off.get_text(strip=True), require_currency=True)
                    if p:
                        sec_candidates.append(p)
            if sec_candidates:
                used_price = min(sec_candidates)
                break
            m = re.search(
                r"(?:ج\.م|EGP|جنيه)\s*([\d,٠-٩]+(?:[\.٫,][\d٠-٩]{1,2})?)|([\d,٠-٩]+(?:[\.٫,][\d٠-٩]{1,2})?)\s*(?:ج\.م|EGP|جنيه)",
                b_txt
            )
            if m:
                p = parse_egp_price(m.group(1) or m.group(2), require_currency=False)
                if p:
                    used_price = p
                    break

    if used_price:
        ref_new = main_price if (main_price and main_price > used_price) else strike_price
        return used_price, ref_new, True

    if strict_used_only:
        price_area_txt = price_block.get_text(" ", strip=True).lower()
        if "used" not in price_area_txt and "مستعمل" not in price_area_txt:
            return None, None, False

    if main_price:
        return main_price, strike_price, False

    return None, None, False

def detect_max_pages(soup):
    max_p = 1
    for el in soup.select(".s-pagination-item"):
        txt = el.get_text(strip=True).translate(AR_TRANS)
        if txt.isdigit():
            val = int(txt)
            if 1 <= val <= 40 and val > max_p:
                max_p = val

    info_bar = soup.select_one('[data-component-type="s-result-info-bar"]')
    if info_bar:
        info_txt = info_bar.get_text(" ", strip=True).translate(AR_TRANS)
        m = re.search(r"(?:of|من)\s+(?:over|أكثر من\s+)?([\d,]+)\s+(?:results|نتيجة|نتائج)", info_txt, re.IGNORECASE)
        if m:
            try:
                total_results = int(m.group(1).replace(",", ""))
                calc_pages = min(40, max(1, math.ceil(total_results / 24)))
                if calc_pages > max_p:
                    max_p = calc_pages
            except ValueError:
                pass
    return max_p if max_p > 1 else 0

def fetch_hidden_dp_price(candidate):
    asin = candidate["asin"]
    status, html_text = fetch_html_smart(f"https://www.amazon.eg/dp/{asin}")
    if not html_text:
        return candidate, None

    try:
        soup = BeautifulSoup(html_text, BS_PARSER)
        used_prices = []

        for sel in ("#usedBuyBox", "#usedAccordionRow", "#olpLinkWidget_feature_div", "#aod-ingress-link", "#mbc"):
            box = soup.select_one(sel)
            if box:
                txt = box.get_text(" ", strip=True)
                if "used" in txt.lower() or "مستعمل" in txt.lower():
                    for off in box.select(".a-price .a-offscreen"):
                        p = parse_egp_price(off.get_text(strip=True), require_currency=True)
                        if p:
                            used_prices.append(p)
                    if not used_prices:
                        m = re.search(
                            r"(?:ج\.م|EGP|جنيه)\s*([\d,٠-٩]+(?:[\.٫,][\d٠-٩]{1,2})?)|([\d,٠-٩]+(?:[\.٫,][\d٠-٩]{1,2})?)\s*(?:ج\.م|EGP|جنيه)",
                            txt
                        )
                        if m:
                            p = parse_egp_price(m.group(1) or m.group(2), require_currency=False)
                            if p:
                                used_prices.append(p)

        if used_prices:
            return candidate, min(used_prices)
        return candidate, None
    except Exception:
        return candidate, None

def fetch_feed(name, url, check_pagination=False, strict_used_only=False):
    status, html_text = fetch_html_smart(url)
    if not html_text:
        return name, status, [], 0

    try:
        soup = BeautifulSoup(html_text, BS_PARSER)
        detected_pages = detect_max_pages(soup) if check_pagination else 0
        items = soup.select('div[data-component-type="s-search-result"], div.s-result-item[data-asin]')
        results = []

        for item in items:
            if is_sponsored(item):
                continue
            asin = item.get("data-asin", "").strip()
            if len(asin) != 10:
                continue

            t_el = (
                item.select_one("h2 a span")
                or item.select_one("h2 span")
                or item.select_one("h2")
                or item.select_one(".a-size-base-plus")
                or item.select_one(".a-size-medium")
            )
            img_el = item.select_one("img.s-image") or item.select_one("img")
            if not t_el:
                continue

            title = t_el.get_text(" ", strip=True)
            if len(title) < 3:
                continue

            price, old_price, is_new_ref = extract_card_prices(item, strict_used_only=strict_used_only)
            if strict_used_only and price is None:
                continue

            img_url = img_el.get("src") if img_el else None

            results.append({
                "asin": asin,
                "title": title,
                "price": price,
                "old_price": old_price,
                "is_new_ref": is_new_ref,
                "img": img_url,
                "source_name": name
            })

        return name, status, results, detected_pages
    except Exception as e:
        return name, f"ERR:{e}", [], 0

def main():
    print("⏳ جاري اختبار اتصال مفتاح Gemini 3 ...")
    ai_ok, ai_msg = test_gemini_connection()
    active_provs = [p for p, _ in CLEAN_BACKUP_APIS]
    backup_info = f"{len(active_provs)} ({', '.join(active_provs)})" if active_provs else "0"

    print(f"🚀 تشغيل الرادار الشامل للأحدث v26 | AI: {ai_msg} | بروكسي احتياطي: {backup_info}")

    if not notify_system(
        f"🆕⚡ <b>تم تشغيل رادار أمازون المستعمل الشامل (v26)!</b>\n"
        f"📡 الوضع: <b>يرسل أي منتج جديد ينزل فوراً</b> (مع أولوية للأجهزة)\n"
        f"🧠 الذكاء الاصطناعي: <b>{html.escape(ai_msg)}</b>"
    ):
        print("❌ تأكد من الرمز السري ورقم الحساب.")
        return

    seen = load_seen()
    cycle = 0
    known_max_pages = 8
    deep_cursor = 2
    rot_cursor = 0

    while True:
        cycle += 1
        t0 = time.time()

        if cycle % 12 == 0 and known_max_pages < 25:
            known_max_pages += 1

        # 1) دائماً في كل جولة: فحص أحدث المنتجات المضافة لمستودع أمازون ريسيل
        feeds = [NEWEST_WAREHOUSE_FEED]

        # 2) التناوب بين مسح باقي صفحات المستودع وبين واجهات الأقسام
        if cycle % 2 == 1:
            if deep_cursor > known_max_pages:
                deep_cursor = 2
            feeds.append((
                f"مستودع ريسيل (ص{deep_cursor})",
                f"https://www.amazon.eg/s?i=warehouse-deals&page={deep_cursor}",
                False,
                False
            ))
            sweep_label = f"الأحدث + ص{deep_cursor}/{known_max_pages}"
            deep_cursor += 1
            if deep_cursor > known_max_pages:
                deep_cursor = 2
        else:
            r_name, r_url, r_chk, r_strict = ROTATING_FEEDS[rot_cursor % len(ROTATING_FEEDS)]
            feeds.append((r_name, r_url, r_chk, r_strict))
            sweep_label = f"الأحدث + {r_name.split(' - ')[0]}"
            rot_cursor += 1

        unique_items = {}
        statuses = []
        empty_deep_page = None

        if is_direct_mode_available():
            for idx, (name, url, chk, strict) in enumerate(feeds):
                if idx > 0:
                    time.sleep(random.uniform(2.0, 3.2))
                name, status, items, det_pages = fetch_feed(name, url, chk, strict)
                statuses.append(status)
                if det_pages > 1:
                    known_max_pages = det_pages
                if status.startswith("DIRECT_OK") or status.startswith("API_"):
                    if name.startswith("مستودع ريسيل (ص") and len(items) == 0:
                        m_p = re.search(r"ص(\d+)", name)
                        if m_p:
                            empty_deep_page = int(m_p.group(1))
                    for it in items:
                        asin = it["asin"]
                        if asin not in unique_items:
                            unique_items[asin] = it
                        else:
                            cur = unique_items[asin]
                            if it["price"] and (not cur["price"] or it["price"] < cur["price"]):
                                unique_items[asin] = it
        else:
            with ThreadPoolExecutor(max_workers=MAX_CONCURRENT_WORKERS) as executor:
                futures = [executor.submit(fetch_feed, name, url, chk, strict) for name, url, chk, strict in feeds]
                for fut in as_completed(futures):
                    name, status, items, det_pages = fut.result()
                    statuses.append(status)
                    if det_pages > 1:
                        known_max_pages = det_pages
                    if status.startswith("DIRECT_OK") or status.startswith("API_"):
                        if name.startswith("مستودع ريسيل (ص") and len(items) == 0:
                            m_p = re.search(r"ص(\d+)", name)
                            if m_p:
                                empty_deep_page = int(m_p.group(1))
                        for it in items:
                            asin = it["asin"]
                            if asin not in unique_items:
                                unique_items[asin] = it
                            else:
                                cur = unique_items[asin]
                                if it["price"] and (not cur["price"] or it["price"] < cur["price"]):
                                    unique_items[asin] = it

        if empty_deep_page:
            known_max_pages = max(2, empty_deep_page - 1)
            deep_cursor = 2

        if not unique_items and all(s in ("NO_BACKUP_AVAILABLE", "BACKUP_FAILED") for s in statuses):
            rem = get_remaining_cooldown()
            wait_sec = max(20, rem + 3)
            reason = LAST_API_ERROR if "BACKUP_FAILED" in statuses else "لا توجد مفاتيح بروكسي احتياطية مفعلة"
            print(f"⏳ توقف مؤقت ({reason}) — انتظار {wait_sec} ثانية...")
            time.sleep(wait_sec)
            continue

        used_direct = any(s == "DIRECT_OK" for s in statuses)
        api_tags = [s.replace("API_", "") for s in statuses if s.startswith("API_")]
        mode_tag = "مباشر مموه" if used_direct else f"API:{','.join(set(api_tags))}"

        hidden_price_candidates = [
            it for it in unique_items.values()
            if it["price"] is None and (seen.get(it["asin"]) is None)
        ]
        hidden_batch = hidden_price_candidates[:MAX_HIDDEN_PRICE_LOOKUPS]

        if hidden_batch:
            for cand in hidden_batch:
                if used_direct:
                    time.sleep(random.uniform(1.8, 2.8))
                cand, dp_price = fetch_hidden_dp_price(cand)
                if dp_price:
                    cand["price"] = dp_price
                else:
                    seen[cand["asin"]] = {
                        "price": 0, "min_price": 0, "max_price": 0,
                        "cycle": cycle, "ts": int(time.time())
                    }

        now_ts = int(time.time())
        new_or_dropped = []

        for asin, entry in unique_items.items():
            price = entry["price"]
            if not price or price <= 0:
                continue

            rec = seen.get(asin)
            if rec is None:
                entry["_alert_type"] = "new"
                new_or_dropped.append(entry)
            else:
                prev_price = rec.get("price", price)
                min_price = rec.get("min_price", prev_price) or price
                max_price = max(rec.get("max_price", prev_price), price)
                prev_cycle = rec.get("cycle", cycle)

                if prev_price == 0 or (cycle - prev_cycle) >= RESTOCK_CYCLES:
                    entry["_alert_type"] = "restock"
                    new_or_dropped.append(entry)
                elif price < (min_price * 0.97) and min_price > 0:
                    entry["_alert_type"] = "all_time_low"
                    entry["_hist_max"] = max_price
                    new_or_dropped.append(entry)
                elif price < (prev_price * 0.97):
                    entry["_alert_type"] = "drop"
                    entry["_prev_price"] = prev_price
                    new_or_dropped.append(entry)
                else:
                    seen[asin] = {
                        "price": price,
                        "min_price": min(price, min_price),
                        "max_price": max_price,
                        "cycle": cycle,
                        "ts": now_ts
                    }

        # تصنيف وتقييم كل المنتجات الجديدة بواسطة Gemini 3 بدون استبعاد أي منتج
        ready_entries = enrich_candidates_with_gemini(new_or_dropped)

        alerts_queue = []
        for entry in ready_entries:
            price = entry["price"]
            old_price = entry.get("old_price")
            is_new_ref = entry.get("is_new_ref", False)
            alert_type = entry.get("_alert_type", "new")

            disc = round(((old_price - price) / old_price) * 100) if (old_price and old_price > price) else 0

            if alert_type == "all_time_low" and entry.get("_hist_max"):
                h_max = entry["_hist_max"]
                h_disc = round(((h_max - price) / h_max) * 100) if h_max > price else disc
                if h_disc > disc:
                    disc = h_disc
                    entry["old_price"] = h_max
                    is_new_ref = False
            elif alert_type == "drop" and entry.get("_prev_price"):
                p_prev = entry["_prev_price"]
                d_disc = round(((p_prev - price) / p_prev) * 100) if p_prev > price else disc
                if d_disc > disc:
                    disc = d_disc
                    entry["old_price"] = p_prev
                    is_new_ref = False

            is_glitch = entry.get("is_glitch", False) or (entry.get("is_high_ticket", False) and price <= 2500) or (disc >= 50)
            alerts_queue.append((entry, disc, is_new_ref, is_glitch, alert_type))

        # الأولوية في الإرسال: غلطات التسعير -> الأجهزة الإلكترونية والمنزلية -> باقي المنتجات -> الأقل سعراً
        alerts_queue.sort(key=lambda x: (not x[3], x[0].get("prio_rank", 3), x[0]["price"], -x[1]))

        sent = 0
        for entry, disc, is_new_ref, is_glitch, alert_type in alerts_queue:
            asin = entry["asin"]
            price = entry["price"]
            rec = seen.get(asin)
            prev_min = rec.get("min_price", price) if (rec and rec.get("min_price", 0) > 0) else price
            prev_max = rec.get("max_price", price) if rec else price

            seen[asin] = {
                "price": price,
                "min_price": min(price, prev_min),
                "max_price": max(price, prev_max),
                "cycle": cycle,
                "ts": now_ts
            }
            sent += 1
            print(f"🆕🎯 [{alert_type.upper()}] {entry.get('category')} | {entry['title'][:24]}... | {price:,.2f} ج.م")
            send_alert(entry, disc, is_new_ref, alert_type)

        save_seen(seen)
        elapsed = round(time.time() - t0, 1)
        delay = get_balanced_delay(sent, used_direct)

        print(f"⚡ جولة ({cycle}) [{mode_tag}] في {elapsed}ث [{sweep_label}]: مفحوص {len(unique_items)} | جديد {sent} | القادم {delay}ث")
        time.sleep(delay)

if __name__ == "__main__":
    main()
