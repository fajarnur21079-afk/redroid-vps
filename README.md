# redroid-vps — Android in the Cloud (pengganti VPS)

Redroid (Android 16 in Docker) berjalan di GitHub Actions:
- **Image redroid-gapps-full:16** — GMS 26.49.34 + Play Store + MindTheGapps lengkap + patch surfaceflinger (view-once bisa dilihat) + fake GPS
- **Jaringan Cloudflare WARP** (egress bersih) + opsi **exit node** Tailscale
- **Tailscale** — akses dari mana saja: `adb connect <node>:5555` + scrcpy
- **Fix checkin Google otomatis** → login Google langsung jalan (2FA ke HP user)
- **TokenRun + Solflare + WhatsApp** terpasang otomatis (release asset)
- Keep-alive 340 menit + re-arm otomatis tiap 6 jam (cron)

## Cara pakai
1. Actions → redroid-vps → Run workflow
2. Tunggu node bergabung — lihat Job Summary untuk IP Tailscale
3. Di komputer Anda:
   ```bash
   adb connect <IP>:5555
   scrcpy --tcpip=<IP>:5555 --max-size=720 --max-fps=25 --video-bit-rate=2M --video-codec=h264 --no-audio
   ```
4. Login Google dari device (2FA ke HP), lalu pakai seperti HP biasa.

## Isi release asset
- `image-v2` — image docker redroid-gapps-full:16 (part aa/ab/ac...)
- `extras-v2` — apk tokenrun & solflare + libh3-patched.so
