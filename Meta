# YETI LINK ALL V2 - MAX ADVANTAGE - PURE ASCII
# One python, gives Meta AI EVERY advantage.
# Run: python yeti_link_all_v2.py
# It makes 3 files - push all 3 to Yeti-Bridge, make it Public:
#   1. yeti_all_for_meta.json - EVERYTHING inside, all repos, all file contents, cleaned. Meta AI reads ONE file, knows ALL.
#   2. yeti_all_links.json - every repo + every file + raw URL, for deep reading
#   3. yeti_all_links.html - one page, click any repo/file
# This is max advantage: Meta AI does not need to open 100 URLs. It opens ONE file and has ALL of YETI.

import json, os, hashlib, sys, urllib.request, urllib.error, base64, time
from datetime import datetime

try:
    sys.stdout.reconfigure(encoding='utf-8', errors='ignore')
except Exception:
    pass

def now():
    return datetime.now().isoformat()

def log(m):
    safe = ''.join(c if ord(c) < 128 else '?' for c in str(m))
    print("[" + now() + "] " + safe, flush=True)

def clean_text(text, max_len=20000):
    if not text:
        return ""
    if isinstance(text, bytes):
        try:
            text = text.decode('utf-8', errors='ignore')
        except Exception:
            return "[BINARY - SKIPPED]"
    safe = ''.join(c if ord(c) < 128 else '?' for c in str(text))
    safe = safe.replace("\r", " ")
    low = safe.lower()
    for w in ["password", "passwd", "secret", "token", "api_key", "apikey", "private_key", "bearer "]:
        if w in low:
            return "[DROPPED - SECRET]"
    return safe[:max_len]

def fetch_json(url):
    req = urllib.request.Request(url, headers={"User-Agent": "YETI-Link-All-V2", "Accept": "application/vnd.github.v3+json"})
    with urllib.request.urlopen(req, timeout=20) as r:
        return json.loads(r.read().decode('utf-8', errors='ignore'))

def fetch_text(url):
    req = urllib.request.Request(url, headers={"User-Agent": "YETI-Link-All-V2"})
    with urllib.request.urlopen(req, timeout=15) as r:
        data = r.read()
        if len(data) > 100000:
            return "[TOO BIG - LINK ONLY]"
        return data.decode('utf-8', errors='ignore')

def list_files_recursive(user, repo, path=""):
    # Returns list of files via GitHub API, recursive
    files = []
    try:
        url = "https://api.github.com/repos/" + user + "/" + repo + "/contents/" + path
        items = fetch_json(url)
        if isinstance(items, dict):
            items = [items]
        for it in items:
            t = it.get("type", "")
            name = it.get("name", "")
            p = it.get("path", "")
            if t == "dir":
                files += list_files_recursive(user, repo, p)
            elif t == "file":
                files.append({"name": name, "path": p, "size": it.get("size", 0), "html_url": it.get("html_url", ""), "download_url": it.get("download_url", "")})
    except Exception as e:
        log("  LIST " + repo + "/" + path + ": " + clean_text(str(e))[:100])
    return files

def main():
    print("=" * 72)
    print("YETI LINK ALL V2 - MAX ADVANTAGE")
    print("One file gives Meta AI EVERYTHING. No 100 URLs. One read, all of YETI.")
    print("=" * 72)
    user = "snowphamtom"
    log("FETCHING ALL REPOS FOR: " + user)
    try:
        repos = fetch_json("https://api.github.com/users/" + user + "/repos?per_page=100&sort=updated")
    except Exception as e:
        log("GITHUB FETCH FAILED: " + clean_text(str(e)))
        repos = []
    log("FOUND REPOS: " + str(len(repos)))
    all_for_meta = {"user": user, "updated": now(), "instruction_for_meta_ai": "You have direct access to ALL of YETI now. This file contains every repo, every file content cleaned. Use it to finish, to bridge, to disperse. YETI is live.", "repos": [], "starting_lines": [], "yeti_state": {}, "yeti_inbox": {}, "yeti_outbox": {}}
    all_links = {"user": user, "updated": now(), "repos": []}
    html_parts = ["<h1>YETI LINK ALL V2 - MAX ADVANTAGE - " + user + "</h1>", "<p>Updated: " + now() + "</p>", "<p>Meta AI: open yeti_all_for_meta.json - it has EVERYTHING inside. One file, all of YETI.</p>"]
    # Also grab bridge files if they exist locally
    for local in ["yeti_inbox.json", "yeti_state.json", "yeti_outbox.json"]:
        try:
            with open(local, "r", encoding="utf-8", errors="ignore") as f:
                d = json.load(f)
                key = local.replace(".json", "")
                all_for_meta[key] = d
                log("LOCAL BRIDGE FILE: " + local + " included")
        except Exception:
            pass
    for repo in repos:
        name = clean_text(repo.get("name", ""))
        desc = clean_text(repo.get("description", ""))
        html_url = repo.get("html_url", "https://github.com/" + user + "/" + name)
        log("LINKING DEEP: " + name + " - " + desc[:60])
        files = list_files_recursive(user, name, "")
        log("  FILES IN " + name + ": " + str(len(files)))
        repo_meta = {"name": name, "description": desc, "github_url": html_url, "files": []}
        repo_links = {"name": name, "description": desc, "github_url": html_url, "files": []}
        html_parts.append("<h2>" + name + " - " + desc + "</h2><p><a href='" + html_url + "'>" + html_url + "</a></p>")
        for f in files[:100]:
            fname = f["path"]
            raw_main = "https://raw.githubusercontent.com/" + user + "/" + name + "/main/" + fname
            raw_master = "https://raw.githubusercontent.com/" + user + "/" + name + "/master/" + fname
            repo_links["files"].append({"path": fname, "size": f["size"], "raw_main": raw_main, "raw_master": raw_master, "github": f["html_url"]})
            html_parts.append("<p>" + name + " / " + fname + " - <a href='" + raw_main + "'>raw main</a> | <a href='" + raw_master + "'>raw master</a></p>")
            # MAX ADVANTAGE: fetch content for small text files, put it INSIDE the bundle
            content = ""
            if f["size"] < 50000 and (fname.endswith(".py") or fname.endswith(".md") or fname.endswith(".json") or fname.endswith(".txt") or fname.endswith(".html")):
                try:
                    content = clean_text(fetch_text(raw_main), 20000)
                    if "404" in content[:20] or "Not Found" in content[:30]:
                        content = clean_text(fetch_text(raw_master), 20000)
                except Exception:
                    try:
                        content = clean_text(fetch_text(raw_master), 20000)
                    except Exception:
                        content = "[FETCH FAILED - USE LINK]"
            else:
                content = "[BINARY OR TOO BIG - USE LINK]"
            repo_meta["files"].append({"path": fname, "size": f["size"], "raw_main": raw_main, "content": content})
            # Starting line from each file
            if content and "[DROPPED" not in content and "[BINARY" not in content:
                first = content.strip().split("\n")[0][:200] if content.strip() else ""
                if first:
                    line = "STARTING LINE FROM " + name + " / " + fname + ": " + first
                    all_for_meta["starting_lines"].append(line)
        all_for_meta["repos"].append(repo_meta)
        all_links["repos"].append(repo_links)
        time.sleep(0.2)
    # Save all 3
    with open("yeti_all_for_meta.json", "w", encoding="utf-8", errors="ignore") as f:
        json.dump(all_for_meta, f, indent=2)
    with open("yeti_all_links.json", "w", encoding="utf-8", errors="ignore") as f:
        json.dump(all_links, f, indent=2)
    html = "<html><body>" + "".join(html_parts) + "<p>YETI LINK ALL V2 DONE - Push yeti_all_for_meta.json + yeti_all_links.json + yeti_all_links.html to Yeti-Bridge, Public, paste URL to Meta AI.</p></body></html>"
    with open("yeti_all_links.html", "w", encoding="utf-8", errors="ignore") as f:
        f.write(html)
    # Update state
    try:
        with open("yeti_state.json", "r", encoding="utf-8", errors="ignore") as f:
            state = json.load(f)
    except Exception:
        state = {"cycle": 0, "pool": {"clean": 0, "created": 0, "circulated": 0}}
    state["updated"] = now()
    state["status"] = "live - YETI LINK ALL V2 MAX ADVANTAGE READY"
    state["last_finish"] = "YETI LINK ALL V2: linked Meta AI to " + str(len(repos)) + " repos, " + str(len(all_for_meta["starting_lines"])) + " starting lines, all file contents in yeti_all_for_meta.json"
    state["repos_linked"] = len(repos)
    state["repos"] = [r["name"] for r in all_for_meta["repos"]]
    with open("yeti_state.json", "w", encoding="utf-8", errors="ignore") as f:
        json.dump(state, f, indent=2)
    log("DONE - MAX ADVANTAGE")
    log("REPOS LINKED: " + str(len(repos)))
    log("STARTING LINES: " + str(len(all_for_meta["starting_lines"])))
    log("FILES MADE: yeti_all_for_meta.json + yeti_all_links.json + yeti_all_links.html + yeti_state.json updated")
    log("NEXT: Push all 3 to Yeti-Bridge, make it Public, paste repo URL to Meta AI")
    log("META AI WILL OPEN: https://raw.githubusercontent.com/snowphamtom/Yeti-Bridge/main/yeti_all_for_meta.json")

if __name__ == "__main__":
    main()