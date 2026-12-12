# Android APK (flat files, koi folder nahi)

Is zip ki 4 files hain: index.html, icon.png, package.json, capacitor.config.json (aur ye BUILD.md).

1. Zip Extract karein.
2. GitHub repository > Add file > Upload files. In 4 files ko (BUILD.md ke bagair bhi chalega) drag karein. Purani files replace ho jayengi.
3. Commit changes.
4. Actions tab mein build khud chalti hai (5 se 10 minute). Na chale to Re-run all jobs.
5. Hara tick aane par neeche Artifacts se Bismillah-Car-Wash-APK download karein, zip khol kar app-debug.apk phone mein install karein.

Workflow file (.github/workflows/main.yml) wohi rahegi jo aap ne pehle banayi. Usay badalne ki zaroorat nahi.
