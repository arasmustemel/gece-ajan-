import datetime
import email.utils
import html
from html.parser import HTMLParser
import json
import os
import re
import smtplib
import ssl
import time
import urllib.error
import urllib.parse
import urllib.request
import xml.etree.ElementTree as ET


USER_AGENT = (
    "Mozilla/5.0 (Windows NT 10.0; Win64; x64) "
    "AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36"
)
TZ_TR = datetime.timezone(datetime.timedelta(hours=3))
MAX_ITEMS = 60
MAX_DESC_LEN = 200
MAX_TEXT_LEN = 1500


class TextExtractor(HTMLParser):
    def __init__(self) -> None:
        super().__init__()
        self.parts: list[str] = []
        self._skip_depth = 0

    def handle_starttag(self, tag: str, attrs: list[tuple[str, str | None]]) -> None:
        if tag.lower() in ("script", "style", "noscript", "svg"):
            self._skip_depth += 1

    def handle_endtag(self, tag: str) -> None:
        if tag.lower() in ("script", "style", "noscript", "svg") and self._skip_depth > 0:
            self._skip_depth -= 1
        elif tag.lower() in ("p", "div", "br", "li", "tr", "h1", "h2", "h3", "h4", "article", "section"):
            self.parts.append("\n")

    def handle_data(self, data: str) -> None:
        if self._skip_depth == 0:
            self.parts.append(data)

    def get_text(self) -> str:
        raw = "".join(self.parts)
        raw = html.unescape(raw)
        lines = [re.sub(r"\s+", " ", line).strip() for line in raw.splitlines()]
        return "\n".join(line for line in lines if line)


def log(msg: str) -> None:
    print(msg, flush=True)


def clean_desc(text: str, limit: int = MAX_DESC_LEN) -> str:
    cleaned = re.sub(r"<[^>]+>", " ", text or "")
    cleaned = html.unescape(cleaned)
    cleaned = re.sub(r"\s+", " ", cleaned).strip()
    if len(cleaned) > limit:
        return cleaned[: limit - 1].rstrip() + "…"
    return cleaned


def decode_bytes(raw: bytes, url: str) -> str:
    if "/eskiler/" in url:
        return raw.decode("windows-1254", errors="replace")
    try:
        return raw.decode("utf-8")
    except UnicodeDecodeError:
        return raw.decode("windows-1254", errors="replace")


def fetch_bytes(
    url: str,
    timeout: int = 30,
    retries: int = 2,
    headers: dict[str, str] | None = None,
) -> bytes:
    req_headers = {"User-Agent": USER_AGENT}
    if headers:
        req_headers.update(headers)
    last_err: Exception | None = None
    for attempt in range(retries + 1):
        try:
            req = urllib.request.Request(url, headers=req_headers, method="GET")
            with urllib.request.urlopen(req, timeout=timeout) as resp:
                return resp.read()
        except Exception as exc:
            last_err = exc
            if attempt < retries:
                time.sleep(2 * (attempt + 1))
    raise RuntimeError(f"{url} alınamadı: {last_err}")


def read_lines_file(path: str) -> list[str]:
    if not os.path.exists(path):
        return []
    with open(path, "r", encoding="utf-8") as f:
        return [line.strip() for line in f if line.strip() and not line.strip().startswith("#")]


def parse_resmi_gazete(date_str: str, status_log: list[str]) -> list[dict]:
    log("Resmî Gazete okunuyor...")
    url = f"https://www.resmigazete.gov.tr/fihrist?tarih={date_str}"
    try:
        raw = fetch_bytes(url, timeout=30, retries=2)
        text = decode_bytes(raw, url)
    except Exception as exc:
        msg = f"Resmî Gazete: HATA ({exc})"
        status_log.append(msg)
        log(msg)
        return []

    item_blocks = re.findall(
        r'<div[^>]*class="[^"]*fihrist-item[^"]*"[^>]*>(.*?)</div>',
        text,
        flags=re.DOTALL | re.IGNORECASE,
    )
    items: list[dict] = []
    for block in item_blocks:
        m = re.search(r'<a[^>]*href="([^"]+)"[^>]*>(.*?)</a>', block, flags=re.DOTALL | re.IGNORECASE)
        if not m:
            continue
        href = html.unescape(m.group(1).strip())
        if href.startswith("/"):
            href = "https://www.resmigazete.gov.tr" + href
        elif not href.startswith("http"):
            href = "https://www.resmigazete.gov.tr/" + href.lstrip("/")
        title = re.sub(r"<[^>]+>", " ", m.group(2))
        title = html.unescape(re.sub(r"\s+", " ", title)).strip()
        title = re.sub(r"^[–—\-−\s]+", "", title).strip()
        if not title or not href:
            continue
        items.append(
            {
                "title": title,
                "url": href,
                "date": date_str,
                "source": "Resmî Gazete",
                "desc": clean_desc(re.sub(r"<[^>]+>", " ", block)),
            }
        )
    status_log.append(f"Resmî Gazete: {len(items)} madde")
    log(f"{len(items)} madde alındı (Resmî Gazete)")
    return items


def parse_rss_feed(
    url: str,
    source_name: str,
    limit: int,
    status_log: list[str],
    cutoff_ts: float | None = None,
) -> list[dict]:
    try:
        raw = fetch_bytes(url, timeout=30, retries=2)
        text = decode_bytes(raw, url)
        root = ET.fromstring(text)
    except Exception as exc:
        msg = f"{source_name}: HATA ({exc})"
        status_log.append(msg)
        log(msg)
        return []

    entries = root.findall(".//item")
    if not entries:
        entries = root.findall(".//{http://www.w3.org/2005/Atom}entry")

    items: list[dict] = []
    for entry in entries:
        title = (entry.findtext("title") or entry.findtext("{http://www.w3.org/2005/Atom}title") or "").strip()
        link = (entry.findtext("link") or "").strip()
        if not link:
            atom_link = entry.find("{http://www.w3.org/2005/Atom}link")
            if atom_link is not None:
                link = (atom_link.attrib.get("href") or "").strip()
        pub_date = (
            entry.findtext("pubDate")
            or entry.findtext("updated")
            or entry.findtext("{http://www.w3.org/2005/Atom}updated")
            or ""
        ).strip()
        desc = (
            entry.findtext("description")
            or entry.findtext("summary")
            or entry.findtext("{http://www.w3.org/2005/Atom}summary")
            or ""
        )
        source_label = source_name
        src_el = entry.find("source")
        if src_el is not None and (src_el.text or "").strip():
            source_label = f"{source_name} ({src_el.text.strip()})"

        if cutoff_ts is not None and pub_date:
            try:
                dt = email.utils.parsedate_to_datetime(pub_date)
                if dt.tzinfo is None:
                    dt = dt.replace(tzinfo=datetime.timezone.utc)
                if dt.timestamp() < cutoff_ts:
                    continue
            except Exception:
                pass

        title = clean_desc(title, 300)
        if not title or not link:
            continue
        items.append(
            {
                "title": title,
                "url": html.unescape(link),
                "date": pub_date[:16] if pub_date else "",
                "source": source_label,
                "desc": clean_desc(desc),
            }
        )
        if len(items) >= limit:
            break

    status_log.append(f"{source_name}: {len(items)} madde")
    log(f"{len(items)} madde alındı ({source_name})")
    return items


def get_seen_urls_from_issues(repo: str, token: str) -> set[str]:
    if not repo or not token:
        return set()
    log("Önceki bülten bağlantıları kontrol ediliyor...")
    url = f"https://api.github.com/repos/{repo}/issues?state=all&per_page=7"
    try:
        raw = fetch_bytes(
            url,
            timeout=30,
            retries=2,
            headers={
                "Authorization": f"Bearer {token}",
                "Accept": "application/vnd.github+json",
            },
        )
        issues = json.loads(raw.decode("utf-8", errors="replace"))
    except Exception as exc:
        log(f"Önceki issue'lar okunamadı: {exc}")
        return set()

    seen: set[str] = set()
    if isinstance(issues, list):
        for issue in issues:
            body = issue.get("body") or ""
            for match in re.findall(r"https?://[^\s\)\]>\"']+", body):
                seen.add(match.rstrip(".,;"))
    return seen


def call_gemini_raw(api_key: str, model: str, prompt: str) -> str:
    url = f"https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent"
    payload = json.dumps({"contents": [{"parts": [{"text": prompt}]}]}).encode("utf-8")
    headers = {
        "x-goog-api-key": api_key,
        "Content-Type": "application/json",
        "User-Agent": USER_AGENT,
    }
    last_err: Exception | None = None
    for attempt in range(3):
        try:
            req = urllib.request.Request(url, data=payload, headers=headers, method="POST")
            with urllib.request.urlopen(req, timeout=180) as resp:
                data = json.loads(resp.read().decode("utf-8", errors="replace"))
            candidates = data.get("candidates") or []
            if not candidates:
                raise RuntimeError("Boş candidates döndü")
            parts = ((candidates[0].get("content") or {}).get("parts")) or []
            text = "".join(p.get("text", "") for p in parts if isinstance(p, dict)).strip()
            if not text:
                raise RuntimeError("Boş metin döndü")
            return text
        except Exception as exc:
            last_err = exc
            if attempt < 2:
                log(f"Gemini hata ({model}), 20 sn bekleniyor... ({exc})")
                time.sleep(20)
    raise RuntimeError(f"{model} başarısız: {last_err}")


def call_gemini_with_fallback(
    api_key: str,
    primary_model: str,
    fallback_model: str,
    prompt: str,
) -> tuple[str, str]:
    try:
        text = call_gemini_raw(api_key, primary_model, prompt)
        return text, primary_model
    except Exception as primary_err:
        if fallback_model and fallback_model != primary_model:
            log(f"Yedek modele geçiliyor: {fallback_model}")
            try:
                text = call_gemini_raw(api_key, fallback_model, prompt)
                return text, f"{fallback_model} (yedek)"
            except Exception as fallback_err:
                raise RuntimeError(f"Ana: {primary_err} | Yedek: {fallback_err}") from fallback_err
        raise


def extract_json_array(text: str) -> list[dict]:
    start = text.find("[")
    if start == -1:
        raise ValueError("JSON dizisi bulunamadı")
    depth = 0
    in_string = False
    escape = False
    end = -1
    for i in range(start, len(text)):
        ch = text[i]
        if escape:
            escape = False
            continue
        if ch == "\\":
            escape = True
            continue
        if ch == '"':
            in_string = not in_string
            continue
        if not in_string:
            if ch == "[":
                depth += 1
            elif ch == "]":
                depth -= 1
                if depth == 0:
                    end = i + 1
                    break
    if end == -1:
        raise ValueError("JSON dizisi kapanmadı")
    parsed = json.loads(text[start:end])
    if not isinstance(parsed, list):
        raise ValueError("JSON sonucu liste değil")
    return parsed


def fetch_page_excerpt(item: dict) -> str:
    url = item["url"]
    fallback = f"Başlık: {item['title']}\nAçıklama: {item.get('desc', '')}".strip()
    try:
        raw = fetch_bytes(url, timeout=30, retries=2)
        text = decode_bytes(raw, url)
        parser = TextExtractor()
        parser.feed(text)
        extracted = parser.get_text()
        if not extracted:
            return fallback
        return extracted[:MAX_TEXT_LEN]
    except Exception:
        return fallback


def create_github_issue(repo: str, token: str, owner: str, title: str, body: str) -> str:
    log("GitHub issue açılıyor...")
    url = f"https://api.github.com/repos/{repo}/issues"
    payload_obj: dict = {"title": title, "body": body}
    if owner:
        payload_obj["assignees"] = [owner]
    payload = json.dumps(payload_obj).encode("utf-8")
    headers = {
        "Authorization": f"Bearer {token}",
        "Accept": "application/vnd.github+json",
        "Content-Type": "application/json",
        "User-Agent": USER_AGENT,
    }
    req = urllib.request.Request(url, data=payload, headers=headers, method="POST")
    with urllib.request.urlopen(req, timeout=30) as resp:
        data = json.loads(resp.read().decode("utf-8", errors="replace"))
    issue_url = data.get("html_url", "")
    log(f"Issue açıldı: {issue_url}")
    return issue_url


def send_gmail_bulletin(
    gmail_address: str,
    app_password: str,
    subject: str,
    markdown_body: str,
    issue_url: str,
) -> None:
    if not gmail_address or not app_password:
        log("Gmail bilgileri eksik, e-posta atlandı.")
        return
    log("E-posta gönderiliyor...")
    clean_pass = re.sub(r"\s+", "", app_password)
    plain_text = f"{markdown_body}\n\nGitHub Issue: {issue_url}".strip()

    html_lines: list[str] = ["<html><body>"]
    for line in markdown_body.splitlines():
        s = line.strip()
        if s.startswith("### "):
            html_lines.append(f"<h3>{html.escape(s[4:])}</h3>")
        elif s.startswith("- "):
            item_line = s[2:]
            m = re.match(r"^\*\[([^\]]+)\]\(([^)]+)\)\*(.*)$", item_line)
            if m:
                t, u, rest = m.group(1), m.group(2), m.group(3)
                html_lines.append(
                    f"<p><strong><a href=\"{html.escape(u)}\">{html.escape(t)}</a></strong>{html.escape(rest)}</p>"
                )
            else:
                html_lines.append(f"<p>{html.escape(item_line)}</p>")
        elif s:
            html_lines.append(f"<p>{html.escape(s)}</p>")
    if issue_url:
        html_lines.append(f'<hr><p><a href="{html.escape(issue_url)}">GitHub Issue bağlantısı</a></p>')
    html_lines.append("</body></html>")
    html_body = "\n".join(html_lines)

    boundary = "===BULLETIN_BOUNDARY==="
    msg_parts = [
        f"From: {gmail_address}",
        f"To: {gmail_address}",
        f"Subject: {subject}",
        "MIME-Version: 1.0",
        f'Content-Type: multipart/alternative; boundary="{boundary}"',
        "",
        f"--{boundary}",
        "Content-Type: text/plain; charset=utf-8",
        "Content-Transfer-Encoding: 8bit",
        "",
        plain_text,
        f"--{boundary}",
        "Content-Type: text/html; charset=utf-8",
        "Content-Transfer-Encoding: 8bit",
        "",
        html_body,
        f"--{boundary}--",
        "",
    ]
    message = "\r\n".join(msg_parts).encode("utf-8")
    context = ssl.create_default_context()
    with smtplib.SMTP_SSL("smtp.gmail.com", 465, timeout=30, context=context) as server:
        server.login(gmail_address, clean_pass)
        server.sendmail(gmail_address, [gmail_address], message)
    log("E-posta gönderildi.")


def main() -> None:
    now_tr = datetime.datetime.now(TZ_TR)
    iso_date = now_tr.strftime("%Y-%m-%d")
    tr_date = now_tr.strftime("%d.%m.%Y")
    cutoff_ts = (now_tr - datetime.timedelta(hours=24)).timestamp()

    interests = read_lines_file("ilgi_alanlari.txt")
    extra_feeds = read_lines_file("kaynaklar.txt")

    repo = os.environ.get("GITHUB_REPOSITORY", "")
    owner = os.environ.get("GITHUB_REPOSITORY_OWNER", "")
    gh_token = os.environ.get("GITHUB_TOKEN", "")
    gemini_key = os.environ.get("GEMINI_API_KEY", "")
    gemini_model = os.environ.get("GEMINI_MODEL", "gemini-4-hydrogen")
    fallback_model = os.environ.get("GEMINI_FALLBACK_MODEL", "gemini-3.8-flash")
    gmail_address = os.environ.get("GMAIL_ADDRESS", "")
    gmail_password = os.environ.get("GMAIL_APP_PASSWORD", "")

    status_log: list[str] = []
    collected: list[dict] = []

    collected.extend(parse_resmi_gazete(iso_date, status_log))

    log("OGM RSS okunuyor...")
    collected.extend(
        parse_rss_feed(
            "https://ogm.meb.gov.tr/meb_iys_dosyalar/xml/rss_duyurular.xml",
            "OGM Duyurular",
            15,
            status_log,
        )
    )

    for interest in interests:
        log(f"Google Haberler aranıyor: {interest}")
        q = urllib.parse.quote(interest)
        url = f"https://news.google.com/rss/search?q={q}+when:1d&hl=tr&gl=TR&ceid=TR:tr"
        collected.extend(
            parse_rss_feed(
                url,
                f"Google Haberler ({interest})",
                5,
                status_log,
                cutoff_ts=cutoff_ts,
            )
        )

    for feed_url in extra_feeds:
        log(f"Ek RSS okunuyor: {feed_url}")
        collected.extend(parse_rss_feed(feed_url, feed_url, 10, status_log))

    seen_urls = get_seen_urls_from_issues(repo, gh_token)
    deduped: list[dict] = []
    batch_urls: set[str] = set()
    for item in collected:
        u = item["url"].rstrip(".,;")
        if u in batch_urls or u in seen_urls:
            continue
        batch_urls.add(u)
        deduped.append(item)
        if len(deduped) >= MAX_ITEMS:
            break

    log(f"Tekilleştirme sonrası toplam {len(deduped)} madde.")
    status_section = "\n## Kaynak durumu\n" + "\n".join(f"- {s}" for s in status_log)

    if not gemini_key:
        err_msg = "GEMINI_API_KEY tanımlı değil."
        preview = "\n".join(
            f"- {i + 1}. {it['title']} ({it['source']})" for i, it in enumerate(deduped[:20])
        )
        body = f"{err_msg}{status_section}\n\n## Toplanan başlıklar\n{preview}"
        issue_url = create_github_issue(repo, gh_token, owner, "Gemini'ye ulaşılamadı", body)
        try:
            send_gmail_bulletin(gmail_address, gmail_password, f"Gemini'ye ulaşılamadı - {tr_date}", body, issue_url)
        except Exception as exc:
            log(f"E-posta hatası: {exc}")
        return

    log("Gemini seçim yapıyor...")
    compact_items = [
        {
            "numara": idx + 1,
            "baslik": it["title"],
            "kaynak": it["source"],
            "tarih": it["date"],
            "aciklama": it["desc"],
        }
        for idx, it in enumerate(deduped)
    ]
    selection_prompt = (
        "Aşağıdaki ilgi alanlarına göre maddeleri seç. "
        "Her ilgi alanı için en ilgili en fazla 3 madde seç, toplamda en fazla 10 madde seç. "
        "Listede olmayan numara uydurma. Yalnızca şu JSON formatında yanıt ver:\n"
        '[{"ilgi_alani": "...", "maddeler": [1, 2]}]\n\n'
        f"İlgi alanları: {json.dumps(interests, ensure_ascii=False)}\n"
        f"Maddeler: {json.dumps(compact_items, ensure_ascii=False)}"
    )

    try:
        sel_text, used_select_model = call_gemini_with_fallback(
            gemini_key, gemini_model, fallback_model, selection_prompt
        )
        sel_json = extract_json_array(sel_text)
    except Exception as exc:
        log(f"Seçim hatası: {exc}")
        preview = "\n".join(
            f"- {i + 1}. {it['title']} ({it['source']})" for i, it in enumerate(deduped[:20])
        )
        body = (
            f"Hata: {exc}\nModel: {gemini_model} (yedek: {fallback_model})"
            f"{status_section}\n\n## Toplanan başlıklar\n{preview}"
        )
        issue_url = create_github_issue(repo, gh_token, owner, "Gemini'ye ulaşılamadı", body)
        try:
            send_gmail_bulletin(gmail_address, gmail_password, f"Gemini'ye ulaşılamadı - {tr_date}", body, issue_url)
        except Exception as mail_exc:
            log(f"E-posta hatası: {mail_exc}")
        return

    time.sleep(5)

    grouped_selection: list[tuple[str, list[int]]] = []
    chosen_indices: list[int] = []
    for entry in sel_json:
        if not isinstance(entry, dict):
            continue
        area = str(entry.get("ilgi_alani") or "").strip()
        nums = entry.get("maddeler") or []
        valid_nums: list[int] = []
        for n in nums:
            try:
                idx = int(n) - 1
            except Exception:
                continue
            if 0 <= idx < len(deduped) and idx not in chosen_indices and len(chosen_indices) < 10:
                valid_nums.append(idx)
                chosen_indices.append(idx)
                if len(valid_nums) >= 3:
                    break
        if area:
            grouped_selection.append((area, valid_nums))

    if not chosen_indices:
        log("Seçilecek madde bulunamadı, özet çağrısı atlandı.")
        body = f"Bugün seçilecek yeni madde bulunamadı.\nModel: {used_select_model}{status_section}"
        issue_url = create_github_issue(repo, gh_token, owner, f"Günlük bülten - {tr_date}", body)
        try:
            send_gmail_bulletin(gmail_address, gmail_password, f"Günlük bülten - {tr_date}", body, issue_url)
        except Exception as mail_exc:
            log(f"E-posta hatası: {mail_exc}")
        return

    log(f"{len(chosen_indices)} maddenin içeriği getiriliyor...")
    articles_payload = []
    for idx in chosen_indices:
        it = deduped[idx]
        excerpt = fetch_page_excerpt(it)
        articles_payload.append(
            {
                "numara": idx + 1,
                "baslik": it["title"],
                "baglanti": it["url"],
                "kaynak": it["source"],
                "tarih": it["date"],
                "metin": excerpt,
            }
        )

    summary_prompt = (
        "Yalnızca verilen metinlere dayan, bilgi uydurma. Başlıkları ve bağlantıları aynen koru. "
        "Yabancı dildeki haberleri Türkçe özetle.\n"
        "Şu biçimde Türkçe Markdown bülten yaz:\n"
        "- Her ilgi alanı bir ara başlık (### ...).\n"
        "- Her madde: *[Başlık](bağlantı)* [Kaynak adı] · tarih, altında 2-3 cümlelik Türkçe özet; "
        "son cümle 'bu neden benim için önemli' sorusuna cevap versin.\n"
        "- İçeriği olmayan ilgi alanı için 'Bugün yeni bir şey yok.' yaz.\n\n"
        f"İlgi alanları: {json.dumps(interests, ensure_ascii=False)}\n"
        f"Gruplar: {json.dumps([{'ilgi_alani': a, 'maddeler': m} for a, m in grouped_selection], ensure_ascii=False)}\n"
        f"Maddeler: {json.dumps(articles_payload, ensure_ascii=False)}"
    )

    log("Gemini özet hazırlıyor...")
    try:
        bulletin_md, used_sum_model = call_gemini_with_fallback(
            gemini_key, gemini_model, fallback_model, summary_prompt
        )
    except Exception as exc:
        log(f"Özet hatası: {exc}")
        preview = "\n".join(
            f"- {i + 1}. {it['title']} ({it['source']})" for i, it in enumerate(deduped[:20])
        )
        body = (
            f"Hata: {exc}\nSeçim modeli: {used_select_model}"
            f"{status_section}\n\n## Toplanan başlıklar\n{preview}"
        )
        issue_url = create_github_issue(repo, gh_token, owner, "Gemini'ye ulaşılamadı", body)
        try:
            send_gmail_bulletin(gmail_address, gmail_password, f"Gemini'ye ulaşılamadı - {tr_date}", body, issue_url)
        except Exception as mail_exc:
            log(f"E-posta hatası: {mail_exc}")
        return

    final_body = (
        f"{bulletin_md.strip()}\n\n"
        f"Model bilgisi: seçim={used_select_model}, özet={used_sum_model}"
        f"{status_section}"
    )
    issue_title = f"Günlük bülten - {tr_date}"
    issue_url = create_github_issue(repo, gh_token, owner, issue_title, final_body)

    try:
        send_gmail_bulletin(gmail_address, gmail_password, issue_title, final_body, issue_url)
    except Exception as mail_exc:
        log(f"E-posta gönderilemedi: {mail_exc}")


if __name__ == "__main__":
    main()
