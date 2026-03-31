# 🦀 OpenClaw Başlangıç Rehberi (Mart 2026)

[![OpenClaw](https://img.shields.io/badge/OpenClaw-v2026.3.22-red)](https://openclaw.ai)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04%20LTS-orange)](https://ubuntu.com)

> **Ubuntu Server üzerinde OpenClaw Kurulumu, Güvenlik, Maliyet Optimizasyonu ve Agent Yönetimi**

OpenClaw'ı Ubuntu Server üzerine kurmak, güvenli hale getirmek, token maliyetlerini minimize etmek ve ilk proje adımlarını oluşturmak için kapsamlı rehber.

---

## 📋 İçindekiler

1. [Hızlı Başlangıç](#1-hızlı-başlangıç)
2. [Kurulum Sonrası Güvenlik](#2-kurulum-sonrası-güvenlik)
3. [Gateway & API Ayarları](#3-gateway--api-ayarları)
4. [Maliyet Optimizasyonu](#4-maliyet-optimizasyonu)
5. [Model Seçimi & Routing](#5-model-seçimi--routing)
6. [Workspace Dosya Yapısı](#6-workspace-dosya-yapısı)
7. [Agent & Subagent Yönetimi](#7-agent--subagent-yönetimi)
8. [Temel Komutlar](#8-temel-komutlar)
9. [Sorun Giderme](#9-sorun-giderme)

---

## 1. Hızlı Başlangıç

### 1.1 Sistem Gereksinimleri

- Ubuntu 24.04 Server
- Minimum **4GB RAM** (8GB önerilir)
- SSH erişimi (opsiyonel)
- OpenRouter API Key (opsiyonel)

### 1.2 Tek Satır Kurulum

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

### 1.3 Kurulum Doğrulama

```bash
openclaw --version  # v2026.3.22 veya üzeri
```

### 1.4 Versiyon Güncelleme

```bash
openclaw update
```

### 1.5 İlk Yapılandırma Sihirbazı

Kurulum sırasında şu ayarları seçin:

| Adım | Önerilen Seçim | Neden |
|:---|:---|:---|
| Provider | OpenRouter | Çoklu model erişimi |
| Gateway Bind | `127.0.0.1` (Loopback) | Dış erişime kapalı, güvenli |
| Auth Method | Token | Otomasyon dostu |
| Token Storage | Plaintext (dosya izinleriyle) | Kişisel kullanım için yeterli |
| Skills | No (sonradan ekle) | Gereksiz bağımlılıkları önler |
| Hooks | `command-logger` + `session-memory` | Audit ve hafıza için kritik |
| Systemd Service | **Yes** | 7/24 kesintisiz çalışma |

### 1.6 Telegram Entegrasyonu

```bash
# Server'da pairing onayı
openclaw pairing approve telegram <KOD>

# Telegram'da bot'a mesaj
/new
```

---

## 2. Kurulum Sonrası Güvenlik

### 2.1 Dosya ve Dizin İzinleri

```bash
# OpenClaw dizinine sadece siz erişin
chmod 700 ~/.openclaw

# Config dosyasını koru
chmod 600 ~/.openclaw/openclaw.json

# Log dosyalarını koru
chmod 600 ~/.openclaw/logs/*.log
```

### 2.2 Firewall (UFW) Yapılandırması

```bash
# Sadece SSH portunu aç
sudo ufw allow 22/tcp
sudo ufw enable

# Durum kontrolü
sudo ufw status
```

### 2.3 Gateway Loopback Doğrulama

```bash
# Gateway'in sadece localhost'ta dinlediğini doğrula
openclaw config get gateway.bind

# Beklenen çıktı: 127.0.0.1
```

### 2.4 Telegram AllowList

```bash
# Telegram User ID'nizi bulun: t.me/userinfobot
# Sadece kendi ID'nize izin verin
openclaw config set channels.telegram.allowFrom '["YOUR_USER_ID"]'
```

### 2.5 SSH Güvenlik

```bash
# Key-based authentication aktif olmalı
# Password login'i kapatın (/etc/ssh/sshd_config)
PasswordAuthentication no
```

### 2.6 Güvenlik Kontrol Listesi

| # | Katman | Durum | Komut |
|:---|:---|:---|:---|
| 1 | Config Dosya İzinleri | ✅ | `chmod 600 ~/.openclaw/openclaw.json` |
| 2 | Dizin İzinleri | ✅ | `chmod 700 ~/.openclaw` |
| 3 | Firewall | ✅ | `sudo ufw enable` |
| 4 | Gateway Loopback | ✅ | `openclaw config get gateway.bind` |
| 5 | Telegram AllowList | ✅ | `channels.telegram.allowFrom` |
| 6 | Systemd User Service | ✅ | `systemctl --user status openclaw-gateway` |

---

## 3. Gateway & API Ayarları

### 3.1 OpenRouter API Key

```bash
# Config dosyasında saklanır (~/.openclaw/openclaw.json)
# Key'i asla paylaşmayın veya Git'e eklemeyin
```

### 3.2 Gateway Yönetimi

#### 3.2.1 Gateway Bind Seçenekleri

| Seçenek | Güvenlik | Telegram Çalışır? | Öneri |
|---------|----------|-------------------|-------|
| **Loopback (127.0.0.1)** | ⭐⭐⭐ En Yüksek | ✅ Evet | **ÖNERİLEN** |
| LAN (0.0.0.0) | ⭐ Düşük | ✅ Evet | ❌ Riskli |
| Tailnet (Tailscale) | ⭐⭐⭐ Yüksek | ✅ Evet | Alternatif |
| Auto | ⭐⭐ Orta | ✅ Evet | İdare eder |

> **Önemli**: Loopback (127.0.0.1) seçin. Telegram polling kullanır, webhook değil. Port 18789 dışarıya kapalıdır.

#### 3.2.2 Systemd Servisi (7/24 Çalışma)

```bash
# Kurulum sırasında veya sonradan:
openclaw gateway install-service

# Servis yönetimi
systemctl --user status openclaw-gateway
systemctl --user restart openclaw-gateway
systemctl --user enable openclaw-gateway  # Otomatik başlatma

# Log izleme
journalctl --user -u openclaw-gateway -f
```

```bash
# Gateway'i başlat
openclaw gateway start

# Gateway'i durdur
openclaw gateway stop

# Config değişikliği sonrası yeniden başlat
openclaw gateway restart

# Logları canlı izle
journalctl --user -u openclaw-gateway -f
```

### 3.3 Telegram: Polling vs Webhook

| Özellik | Polling | Webhook |
|:---|:---|:---|
| Gecikme | 1-3 saniye | 0.5-1 saniye |
| Kurulum | Kolay (bot token yeterli) | Orta (HTTPS + public IP) |
| Güvenlik | Yüksek (giden bağlantı) | Orta (gelen bağlantı) |
| Loopback Uyum | ✅ Evet | ❌ Hayır |

> **Öneri:** Loopback seçtiyseniz Polling otomatik aktif olur. Port açmaya gerek yok.

---

## 4. Maliyet Optimizasyonu

### 4.1 Token Tüketiminin Ana Kaynakları

1. **Workspace dosyaları**: Her istekte yüklenir (~37.500 token)
2. **Heartbeat**: Her 30 dakikada tam context ile çalışır (~170.000 token)
3. **Session birikimi**: Tool çıktıları birikir, context şişer

### 4.2 Optimizasyon Adımları

```bash
# 1. Heartbeat'i kapat veya hafiflet
openclaw config set agents.defaults.heartbeat.every "0m"  # Kapat
# VEYA
openclaw config set agents.defaults.heartbeat.lightContext true
openclaw config set agents.defaults.heartbeat.isolatedSession true

# 2. Context pruning (cache-ttl modu)
openclaw config set agents.defaults.contextPruning.mode "cache-ttl"
openclaw config set agents.defaults.contextPruning.ttl "45m"

# 3. Bootstrap limitlerini daralt
openclaw config set agents.defaults.bootstrapMaxChars 8000
openclaw config set agents.defaults.bootstrapTotalMaxChars 40000

# 4. Compaction modelini ucuzlaştır
openclaw config set agents.defaults.compaction.model "openrouter/anthropic/claude-haiku-3.5"

# 5. Prompt cache'i aktif et
openclaw config set models.cache.enabled true
openclaw config set models.cache.ttl 3600

# 6. Task timeout (sonsuz döngüleri önle)
openclaw config set agents.defaults.taskTimeout 300

# Değişiklikleri uygula
openclaw gateway restart
```

### 4.3 Workspace Dosyalarını Küçültme (Vault Stratejisi)

**Hedef boyutlar** (her mesajda yüklenir):

| Dosya | Hedef | İçerik |
|:---|:---|:---|
| `SOUL.md` | < 1 KB | Kişilik, ton, temel kurallar |
| `AGENTS.md` | < 2 KB | Görev talimatları, routing |
| `MEMORY.md` | < 3 KB | Sadece pointer'lar (detaylar vault/) |
| `TOOLS.md` | < 1 KB | Araç isimleri, tek satırlık notlar |
| **Toplam** | **< 8 KB** | (~2.000 token) |

```bash
# Detayları vault/ dizinine taşı
mkdir -p ~/.openclaw/workspace/vault/{projects,reference,archive}

# Örnek MEMORY.md yapısı:
# - Proje A -> vault/projects/project-a.md
# - Finans notları -> vault/projects/finance.md
```

### 4.4 Beklenen Tasarruf

| Optimizasyon | Tasarruf |
|:---|:---|
| Heartbeat kapatma | %40-50 |
| Context pruning | %25-30 |
| Workspace küçültme | %15-20 |
| Prompt cache | %80-90 (tekrar eden) |
| **Toplam** | **%90+** |

### 4.5 Model Seçimi

```bash
# Günlük kullanım için ucuz modellerden birini tercih edebilirsiniz.
openclaw config set models.default "openrouter/deepseek/deepseek-v3.2"

# Failover model (yedek) set edebilirsiniz. Örneğin;
openclaw config set models.failover "openrouter/meta-llama/llama-3.1-8b-instruct:free"
```

### 4.6 Heartbeat Optimizasyonu

```bash
# Heartbeat'i kapat (manuel tetikleme için)
# openclaw.json içinde:
"heartbeat": {"every": "0m"}

# VEYA lightContext aktif et
# Heartbeat başına 170K→5K token düşer
```

### 4.7 Context Pruning

```json
{
  "agents": {
    "defaults": {
      "contextPruning": {
        "mode": "cache-ttl",
        "ttl": "45m"
      }
    }
  }
}
```

### 4.8 Ek Optimizasyonlar ve Beklenen Tasarruf

| Optimizasyon | Tahmini Tasarruf |
|:---|:---|
| Prompt Cache | %80-90 |
| Task Timeout | %10-15 |
| Token Limitleri | %20-30 |
| Ekonomik Model | %100 (temel kullanım) |
| **Toplam** | **%90+** |

---

## 5. Model Seçimi & Routing

### 5.1 Model Katmanlandırma Stratejisi

| Görev Tipi | Model | Maliyet |
|:---|:---|:---|
| Sınıflandırma, Routing | Gemini Flash, Haiku | $ |
| Orta Seviye (özetleme) | Kimi K2.5, DeepSeek V3 | $$ |
| Kompleks (kod, mimari) | Claude Sonnet/Opus | $$$ |

### 5.2 Önerilen Ucuz Modeller

| Model ID | Özellik |
|:---|:---|
| `openrouter/minimax/minimax-m2.7` |
| `openrouter/minimax/minimax-m2.5` |
| `openrouter/deepseek/deepseek-v3.2` |

### 5.3 Model Değiştirme

```bash
# Varsayılan modeli değiştir
openclaw config set agents.defaults.model.primary "openrouter/anthropic/claude-sonnet-4.6"

# Gateway restart şart
openclaw gateway restart
```

---

## 6. Workspace Dosya Yapısı

### 6.1 Dizin Yapısı

```text
~/.openclaw/
├── openclaw.json           # Ana config
├── workspace/
│   ├── AGENTS.md           # ⭐ Çalışma talimatları
│   ├── SOUL.md             # ⭐ Kişilik ve sınırlar
│   ├── IDENTITY.md         # Ajan kimliği
│   ├── USER.md             # Kullanıcı profili
│   ├── HEARTBEAT.md        # Zamanlanmış kontroller
│   ├── TOOLS.md            # Araç notları
│   ├── MEMORY.md           # Uzun vadeli hafıza
│   ├── skills/             # Özel skill'ler
│   ├── memory/             # Günlük loglar (YYYY-MM-DD.md)
│   └── .secrets/           # API key'ler (gitignore!)
├── agents/
│   └── main/sessions/      # Oturum geçmişi
├── logs/                   # Gateway ve ajan logları
└── cache/                  # Prompt cache
```

### 6.2 Kritik Dosyalar ve Hedef Boyutlar

| Dosya | Hedef Boyut | Açıklama |
|:---|:---|:---|
| `SOUL.md` | < 500 karakter | Kişilik, ton, temel kurallar |
| `AGENTS.md` | < 1.500 karakter | Görev talimatları, routing |
| `IDENTITY.md` | < 200 karakter | İsim, emoji, tema |
| `USER.md` | < 500 karakter | Kullanıcı tercihleri |
| `TOOLS.md` | < 500 karakter | Araç endpoint'leri |
| `HEARTBEAT.md` | 0 karakter | Heartbeat kapalıysa boşalt |
| `MEMORY.md` | < 1.500 karakter | Sadece pointer'lar |
| **TOPLAM** | **< 5.000 karakter** | Her mesajda yüklenen context |

### 6.3 BOOTSTRAP.md Kuralı

```bash
# ⚠️ BOOTSTRAP.md KESİNLİKLE SİLİNMELİ
# Silinmezse agent her session'da kimliğini sıfırlar

rm ~/.openclaw/workspace/BOOTSTRAP.md
```

### 6.4 HEARTBEAT.md Yönetimi

```bash
# Heartbeat kapalıysa dosyayı boşalt (silme)
echo "# HEARTBEAT.md" > ~/.openclaw/workspace/HEARTBEAT.md
```

---

## 7. Agent & Subagent Yönetimi

### 7.1 Çoklu Agent Yapısı

Her agent'ın kendi workspace'i ve `SOUL.md`'si olur:

```bash
# Yeni agent oluştur
openclaw agents create work-assistant
openclaw agents create personal-assistant

# Ajan modelini ayarla
openclaw agents config set work-assistant.model "openrouter/anthropic/claude-3.5-sonnet"

# Ajana araç ekle
openclaw agents tools add work-assistant file_editor terminal
```

### 7.2 Subagent Spawn (Ağır İşlemler İçin)

```bash
# TUI içinde
/spawn

# Büyük dosya okuma, web scraping gibi işlemleri izole et
# Sub-agent izole çalışır, sonucu ana ajana döner
# Ana session'ın context'i temiz kalır
```

### 7.3 Session Yönetimi

| Komut | Açıklama | Ne Zaman |
|:---|:---|:---|
| `/new` | Yeni session başlat | Konu değiştiğinde |
| `/reset` | Session'ı sıfırla (memory korunur) | Context şiştiğinde |
| `/compact` | Context'i sıkıştır | Token tasarrufu için |
| `/cost` | Token kullanımını göster | Maliyet takibi |
| `/tasks` | Arka plan görevleri | Durum kontrolü |

---

## 8. Temel Komutlar

### 8.1 Gateway Yönetimi

```bash
openclaw gateway start|stop|restart|status
systemctl --user status openclaw-gateway
journalctl --user -u openclaw-gateway -f
```

### 8.2 Config Yönetimi

```bash
openclaw config get <key>
openclaw config set <key> <value>
openclaw config list
openclaw config edit
```

### 8.3 Skills & Plugins

```bash
# Skill ara
openclaw skills search notion
openclaw skills search excel

# Skill kur
openclaw skills install notion-writer

# Kurulu skill'leri listele
openclaw skills list

# Plugin yönetimi
openclaw plugins list
openclaw plugins install <slug>
```

### 8.4 Teşhis & Log

```bash
# Sistem teşhisi
openclaw doctor
openclaw doctor --fix

# Logları izle
openclaw logs --follow
openclaw logs --tail 100
```

### 8.5 Context İzleme

```bash
# Hangi dosya ne kadar context kaplıyor?
/context list
/context detail

# Token kullanımını göster
/usage tokens
```

### 8.6 Tool Whitelist (En Büyük Kazanım)

Varsayılan skill'leri devre dışı bırakarak context'i küçültün:

```bash
# Gereksiz skill'leri kapat
openclaw config set skills.entries.clawhub.enabled false
openclaw config set skills.entries.healthcheck.enabled false
openclaw config set skills.entries.node-connect.enabled false
openclaw config set skills.entries.tmux.enabled false
openclaw config set skills.entries.video-frames.enabled false
openclaw config set skills.entries.weather.enabled false
openclaw config set skills.entries.skill-creator.enabled false

# Tool whitelist (sadece gerekli araçlar)
openclaw config set tools.allow '["exec","read","write","fetch","stealthy_fetch","web_fetch","session_status","memory_search","memory_get"]'

# Gateway restart
openclaw gateway restart
```

---

## 9. Sorun Giderme

### 9.1 "Memory failed" Hatası

**A**: Memory dosyası yazma izni veya disk alanı sorunu. Kontrol et:

```bash
chmod 700 ~/.openclaw/workspace/memory
df -h ~/.openclaw
```

### 9.2 Model 404 Hatası

**A**: OpenRouter'da model ID değişmiş olabilir. Güncelle:

```bash
openclaw models refresh
openclaw config set models.default "openrouter/minimax/minimax-m2.7"
```

### 9.3 Telegram Bot Cevap Vermiyor

**A**:

1. `systemctl --user status openclaw-gateway`
2. `openclaw logs --follow | grep telegram`
3. Allowlist kontrolü: `openclaw config get channels.telegram.allowFrom`

### 9.4 Agent Her Session'da "Merhaba, Ben Yeni Bir Asistanım" Diyor

**Sorun:** `BOOTSTRAP.md` silinmemiş.

**Çözüm:**

```bash
rm ~/.openclaw/workspace/BOOTSTRAP.md
```

### 9.5 Yüksek Token Tüketimi

**Kontrol Listesi:**

1. Heartbeat'i kapat.
2. Context pruning aktif et.
3. Workspace dosyalarını <5KB'ye indir.
4. Prompt cache aktif et.
5. `/context list` ile şişmiş dosyaları tespit et.

---

## 📚 Kaynaklar

- [OpenClaw Resmi Dokümantasyon](https://docs.openclaw.ai)
- [GitHub Repository](https://github.com/openclaw/openclaw)
- [ClawHub Skill Marketplace](https://clawhub.ai)
- [OpenRouter Model Listesi](https://openrouter.ai/models)

---

## 📝 Notlar

- Bu rehber **Mart 2026** itibarıyla OpenClaw v2026.3.24+ için geçerlidir.
- Tüm komutlar Ubuntu Server 24.04 üzerinde test edilmiştir.
- API key'lerinizi asla Git repository'sine eklemeyin.
- Düzenli yedekleme: `cp ~/.openclaw/openclaw.json ~/.openclaw/openclaw.json.backup`

---
