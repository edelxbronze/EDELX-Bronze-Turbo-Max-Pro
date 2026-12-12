# EDELX Bronze Turbo Max Pro — v3.1.339 Kod Haritası

Kaynak: GitHub Release `v3.1.339` → `EDELX-Bronze-Turbo-Max-Pro-3.1.339-SIGNED.zip` (647 860 bayt, 10.12.2026)
Kapsam: 178 dosya · 63 PHP modülü · ~28 550 PHP satırı · düz (kök seviyesi) yerleşim, `includes/` yok.

**Doğrulama (bu oturumda yapıldı):**
- `release-integrity-manifest.json` (schema 1, policy `hybrid-strict-v1`): 63 PHP + 113 asset SHA-256, 176 SHA-512 kaydı → **hepsi eşleşiyor**, eksik dosya yok.
- `php -l` → 63 PHP dosyasının **hepsi sözdizimi hatasız**.
- Not: `RELEASE-NOTES.txt` en üstte 3.1.337'de kalıyor ve son QA dosyası `QA-3.1.337.txt`; 3.1.338/3.1.339 notları yalnızca `readme.txt` içinde.

---

## 1. Önyükleme akışı (`edelx-bronze-turbo-max-pro.php`)

```
WordPress plugin yükle
 └─ PHP < 7.4 ? → admin uyarısı, DUR
 └─ release-integrity.php  → edelx_btm_release_integrity_check()
     ├─ GEÇERSİZ → sayfa önbelleğini bypass et, admin uyarısı,
     │             minimal deactivation hook (cron + drop-in temizliği), DUR
     └─ GEÇERLİ ↓
 └─ logo-integrity.php (yalnız uyarı, özellikleri kapatmaz)
 └─ cron_schedules uyumluluk filtresi (every_minute, secnin_fifteen_minutes)
 └─ ÇEKİRDEK (her istekte, sırayla) ───────────────────────────────┐
 │   php-compat · wp-compat · feature-access · update-package-guard │
 │   compat-detection · helpers · hosting-conflict-guard            │
 │   hestia-compat · cloudpanel-compat · sanitize-helpers           │
 │   security-guard · section-updater · frontend · cron · real-cron │
 │   simple-cache · apc-rules · apcu-policy · apc-storage           │
 │   cache-tiers · apc-health · apc-events · advanced-micro-cache   │
 │   persistent-object-cache · hooks                                │
 └──────────────────────────────────────────────────────────────────┘
 └─ is_admin()      → + cpanel-plesk-compat · hosting-admin · scorecards
 │                     · filesystem-fix · admin-menus (→ 12 admin parçası)
 └─ admin/cron/CLI  → edelx_btm_load_maintenance() → 7 maintenance-* dosyası
 └─ cron/CLI        → admin-license · admin-license-licers · admin-license-updates
 └─ WP_CLI          → wp-cli.php
 └─ activation/deactivation/uninstall hook'ları (hooks.php: edelx_activation / edelx_deactivation)
```

Ziyaretçi (frontend) isteği: maintenance, admin ve lisans/güncelleme kodu **yüklenmez**.

---

## 2. Katmanlara göre modül haritası

### A. Bütünlük & güncelleme güvenliği
| Dosya | Satır | Rol |
|---|---:|---|
| release-integrity.php | 316 | Manifest SHA-256 doğrulaması; başarısızsa eklentiyi kapatır, sayfa önbelleğini duraklatır |
| update-package-guard.php | 200 | Gelen güncelleme paketini kurulu doğrulayıcı ile kontrol eder (paketten kod çalıştırmaz) |
| publisher-signature.php | 117 | Yayıncı imzası doğrulama (OpenSSL, yoksa yerleşik) → `mldsa-verify.php` |
| mldsa-verify.php | 296 | Saf PHP ML-DSA-65 (FIPS 204) doğrulama — `EDELX_BTM_Keccak`, `EDELX_BTM_ML_DSA_65` |
| logo-integrity.php | 38 | Logo bütünlüğü (yalnız uyarı) |
| publisher-keyring.json, release-integrity-manifest.json, release-integrity-signature-v2.txt | — | Anahtar halkası, manifest, imza |

### B. Uyumluluk & ortam tespiti
| Dosya | Satır | Rol |
|---|---:|---|
| php-compat.php | 106 | PHP 7.4+ yardımcıları (erken yüklenir) |
| wp-compat.php | 394 | WP sürüm uyumluluğu, güvenli cron planlama sarmalayıcıları |
| compat-detection.php | 1387 | Eklenti/tema/sunucu çakışma tespiti (7 filtre) |
| hosting-conflict-guard.php | 181 | Panel seçimi kilitleri, çakışma koruması |
| hestia-compat.php | 1057 | HestiaCP + Nginx FastCGI cache purge (`edelx_hestia_nginx_cache_purge_event`) |
| cloudpanel-compat.php | 324 | CloudPanel + Varnish purge (`edelx_cloudpanel_varnish_purge_event`) |
| cpanel-plesk-compat.php | 184 | cPanel/Plesk tespiti (yalnız admin) |
| hosting-admin.php | 220 | Hosting paneli seçimi ekranı (yalnız admin) |
| filesystem-fix.php | 306 | Doğrudan dosya sistemi yazma onarımı (yalnız admin) |

### C. Önbellek motoru (APC = Advanced Page Cache)
| Dosya | Satır | Rol |
|---|---:|---|
| advanced-micro-cache.php | 1191 | Ana sayfa önbelleği: `advanced-cache.php` drop-in yönetimi, **61 action** ile içerik değişikliği → purge (save_post, term, yorum, menü, tema, Elementor, FSE şablonları…) |
| apc-rules.php | 1182 | Önbelleklenebilirlik kuralları (cookie, Vary, Cache-Control, editör istekleri) |
| apc-storage.php | 763 | Giriş okuma/yazma, kanonik anahtar, Memory Guard (`edelx_apc_get_cached_entry`) |
| cache-tiers.php | 1172 | Katmanlar: RAM/APCu + Secure Disk V3, imzalı disk girişleri, nesil (epoch) rotasyonu |
| apc-health.php | 574 | Önbellek sağlık metrikleri, Site Health |
| apc-events.php | 477 | Purge olayları, son rotasyon kaydı (`edelx_ram_last_rotation`) |
| apcu-policy.php | 57 | APCu politika okuyucu (drop-in'e de gömülü) |
| simple-cache.php | 25 | No-op köprü |
| persistent-object-cache.php | 563 | `object-cache.php` drop-in sahipliği/senkronu |
| apcu-object-cache-dropin.php | 892 | Bağımsız APCu nesne önbelleği — `EDELX_APCu_Object_Cache` (vault, Secure APCu lanes) |
| section-updater.php | 304 | Atomik kilitli bölüm güncelleme, ertelenmiş purge/build sync |
| nginx-cache-protection.conf | — | Nginx koruma örneği |

### D. Cron, bakım & veritabanı
| Dosya | Satır | Rol |
|---|---:|---|
| cron.php | 190 | Günlük/haftalık temizlik planlaması + retry |
| real-cron.php | 1590 | Yerel Cron Watchdog motoru — `EdelX_BTM_Real_Cron` |
| maintenance-settings.php | 449 | Bakım ayarları |
| maintenance-transients.php | 699 | Süresi dolmuş transient temizliği |
| maintenance-db.php | 1202 | DB temizlik işlemleri (revizyon, spam, yetim kayıt…) |
| maintenance-db-guard.php | 420 | DB Guard güvenlik sınırları |
| maintenance-cron.php | 1120 | Bakım cron koordinatörü |
| maintenance-cache.php | 615 | Bakım sonrası önbellek işlemleri |
| maintenance-admin.php | 340 | Bakım admin yardımcıları |
| frontend.php | 28 | `WP_POST_REVISIONS` saygısı |

### E. Güvenlik
| Dosya | Satır | Rol |
|---|---:|---|
| security-guard.php | 286 | Güvenlik başlıkları, login koruması, editör/page-builder istisnaları |
| feature-access.php | 150 | Yerel özellik erişimi (lisans özellik kilitlemez) |
| sanitize-helpers.php | 3 | Yer tutucu |

### F. Admin arayüzü (`admin-menus.php` yükler)
Menü: **EdelX** (`edelx-dashboard`) → Dashboard · Scorecards · Settings · Optimizations · Filesystem Fix · Cron & DB Guard · DB Counter · Logs · License · Reset Settings

| Dosya | Satır | Rol |
|---|---:|---|
| admin-common.php | 405 | Menü kaydı, ortak stil (READABLE UI V2) |
| admin-view-helpers.php | 102 | Görünüm yardımcıları |
| admin-actions.php | 369 | Form/POST işleyicileri |
| admin-pages-general.php | 243 | Settings + Optimizations → `*-view-runtime.php` (talep üzerine) |
| admin-pages-config.php | 332 | Cron & DB Guard sayfası |
| admin-pages-db-counter.php | 896 | DB Counter → `admin-db-counter-view-runtime.php` |
| admin-db-counter-data.php | 140 | Giriş noktaları → `admin-db-counter-data-runtime.php` (559) |
| admin-object-cache-diagnostic.php | 389 | Object cache tanılama + drop-in senkron |
| live-self-test.php | 555 | Live Cache Self-Test (CDN/origin, HMAC proof, disk round-trip) |
| scorecards.php / scorecards-runtime.php | 40 / 229 | Skor kartları |
| admin-license.php | 156 | Lisans bölümü, sağlayıcı arayüzü |
| admin-license-licers.php | 192 | Licers bağlayıcısı (Ed25519, ext-sodium) |
| admin-license-updates.php | **2046** | En büyük dosya: Licers + GitHub Releases güncelleme kanalı, arka plan kontrolleri (18 action, 7 filter) |
| assets/update-poll.js, assets/edelx-logo.png | — | Güncelleme durum yoklayıcı, logo |

### G. Yaşam döngüsü & CLI
| Dosya | Satır | Rol |
|---|---:|---|
| hooks.php | 173 | `edelx_activation`, `edelx_deactivation`, build marker |
| uninstall.php → uninstall-cleanup.php | 18 / 432 | EDELX'e ait durumun temizlenmesi |
| wp-cli.php | 218 | `wp edelx status \| integrity \| cache \| object_cache \| dropins \| cleanup` |

---

## 3. Dış yüzey (entry point'ler)

**admin-post:** `edelx_apc_purge_page`, `edelx_cloudpanel_probe`, `edelx_cloudpanel_save`, `edelx_hestia_save_compat`, `edelx_hestia_test_purge`, `edelx_hosting_save_selection`, `edelx_license_action`, `edelx_live_self_test`, `edelx_oc_diagnostic_start`, `edelx_oc_sync_dropin`, `edelx_run_full_optimization`, `edelx_update_poll_script`, `edelx_update_status`

**AJAX:** `edelx_background_jobs`, `edelx_refresh_logs`, `edelx_update_activation_status`, `edelx_update_status`

**Cron olayları:** `edelx_daily_cleanup_event`, `edelx_weekly_cleanup_event`, `edelx_daily/weekly_cleanup_retry_event`, `edelx_full_cleanup_event`, `edelx_real_cron_event`, `edelx_apc_disk_cache_prune_event`, `edelx_section_updater_deferred_cache_purge`, `edelx_section_updater_deferred_build_sync`, `edelx_apc_deferred_upgrader_cache_purge`, `edelx_apc_run_scheduled_homepage_prewarm`, `edelx_apc_deferred_option_purge`, `edelx_licers_auto_update_event`, `edelx_btm_license_weekly_audit`, `edelx_btm_license_background_check`, `edelx_hestia_nginx_cache_purge_event`, `edelx_cloudpanel_varnish_purge_event`

**wp-content drop-in'leri:** `advanced-cache.php` (işaret `EDELX-APC-DROPIN`, `WP_CACHE` true olmalı), `object-cache.php` (işaret `EDELX-OBJECT-CACHE-DROPIN`)

---

## 4. Belgeler (paket içi)
- Kurulum: APCU-LITE, CLOUDPANEL, CRON, HESTIA, HOSTING-CPANEL-PLESK, RAM-CACHE
- Tasarım: CACHE-CONSISTENCY, CACHE-LAYERS, CACHE-OPTIONS, CONTENT-PRELOAD, INTELLIGENT-INVALIDATION, SMART-HTML-CACHE, MEMORY-EFFICIENCY, CORE-STABILITY, HYBRID-HARDENING, COPY-PROTECTION
- Sürüm: RELEASE-NOTES, RELEASE-SIGNING-INFO, BRAND-NOTICE, readme.txt, QA-3.1.241 … QA-3.1.337 (93 dosya)
- Çeviri: languages/edelx-bronze-turbo-max-pro.pot

## 5. v3.1.339'da yeni (readme.txt)
CDN/origin tanılama tutarlılığı: Live Cache Self-Test Cloudflare, QUIC.cloud, LiteSpeed ve FastCGI önbellek durumunu EdelX'ten ayrı raporlar; taze challenge'lar kuruluma bağlı HMAC ile doğrulanır, tekrar/eksik yanıtlar reddedilir; son purge çağıranının adı eklendi; isteğe bağlı `EDELX_LST_ORIGIN_IP` ile doğrudan origin testi (CDN'e geri düşmez). Önbellek anahtarları, depolama, güvenlik kapıları, lisans ve güncelleme doğrulaması değişmedi.
