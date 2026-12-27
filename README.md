<p align="center">
  <img src="logo.png" alt="STORM REMOTE CONTROL" width="128" height="128"/>
</p>

<h1 align="center">STORM REMOTE CONTROL</h1>

<p align="center">
  <img src="https://img.shields.io/badge/%D0%9F%D0%BB%D0%B0%D1%82%D1%84%D0%BE%D1%80%D0%BC%D0%B0-Windows_10_%2F_11-3b82f6?style=for-the-badge" alt="Платформа Windows 10 / 11"/>
  <img src="https://img.shields.io/badge/%D0%A1%D1%82%D0%B5%D0%BA-C%23_%2F_WinUI_3-8b5cf6?style=for-the-badge&logo=dotnet&logoColor=white" alt="Стек C# / WinUI 3"/>
  <img src="https://img.shields.io/badge/%D0%A1%D0%B5%D1%82%D1%8C-P2P_UDP_%2F_STUN-06b6d4?style=for-the-badge" alt="Сеть P2P UDP / STUN"/>
  <img src="https://img.shields.io/badge/%D0%A8%D0%B8%D1%84%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-AES--256--GCM-10b981?style=for-the-badge" alt="Шифрование AES-256-GCM"/>
  <img src="https://img.shields.io/badge/%D0%9F%D0%BE%D1%82%D0%BE%D0%BA-%D0%B4%D0%BE_144_FPS-f59e0b?style=for-the-badge" alt="Поток до 144 FPS"/>
  <img src="https://img.shields.io/badge/%D0%98%D0%BD%D1%82%D0%B5%D1%80%D1%84%D0%B5%D0%B9%D1%81-6_%D1%8F%D0%B7%D1%8B%D0%BA%D0%BE%D0%B2_%2F_8_%D1%82%D0%B5%D0%BC-ec4899?style=for-the-badge" alt="Интерфейс 6 языков / 8 тем"/>
</p>

## Описание

**STORM REMOTE CONTROL** - высокопроизводительный программный комплекс на базе C# и WinUI 3 для защищённого удалённого доступа, управления рабочим столом, трансляции экрана и двусторонней передачи файлов между компьютерами под управлением Windows по прямому P2P-каналу и через интернет. Приложение объединяет аппаратный захват и кодирование видеопотока с частотой до 144 FPS, сквозное криптографическое шифрование канала связи, двухоконный файловый менеджер, синхронизацию буфера обмена и встроенный защищённый чат, опираясь на собственный сигнальный сервер StormSignalingServer и пакет установщика.

## Происхождение и форки

Оригинальная разработка в составе экосистемы STORM SOFT, объединяющая настольное клиентское приложение `StormRemoteControl` и сервер сигнализации `StormSignalingServer`.

## Описание технологического стека

- **Платформа и фреймворк**: C#, .NET, WinUI 3 (Windows App SDK) и библиотека графического рендеринга Win2D.
- **Сетевой стек**: прямой обмен по P2P UDP Hole Punching, STUN (RFC 5389) и WebSocket JSON-сигнализация через `StormSignalingServer`.
- **Криптография**: сквозное шифрование канала AES-256-GCM, обмен ключами ECDH P-256, аутентификация пакетов HMAC-SHA256.
- **Видеозахват и сжатие**: Windows.Graphics.Capture API, аппаратное кодирование Media Foundation (NVENC / AMF / QSV) и тайловая JPEG дельта-компрессия.
- **Интерфейс и инфраструктура**: объёмный 3D-интерфейс с тактильной отдачей, поддержка 8 визуальных тем и 6 языков, скрипты упаковки и проверки (`build_installer.bat`, `test.ps1`).

## Ключевые возможности

- **Удалённый рабочий стол высокой чёткости**: плавная передача видеопотока с частотой до 144 FPS, адаптивным битрейтом, минимальной задержкой и тайловой JPEG дельта-компрессией.
- **Двухоконный файловый менеджер**: быстрое перемещение, копирование и управление файлами между локальным и удалённым ПК с поддержкой горячих клавиш.
- **Интегрированный защищённый чат**: обмен текстовыми сообщениями внутри активной сессии без использования сторонних мессенджеров.
- **Прямой ввод и системные комбинации**: точная передача событий мыши и клавиатуры, включая специальные сочетания клавиш (Ctrl+Alt+Del, Alt+Tab, Win).
- **Синхронизация буфера обмена**: двусторонний обмен текстом между локальной и удалённой системами в реальном времени.
- **Сквозная защита сессии**: шифрование трафика по алгоритму AES-256-GCM с обменом ключами ECDH P-256 и аутентификацией HMAC-SHA256.
- **Единая система оформления и мультиязычность**: мгновенное переключение 8 тем оформления (STORM DARK, STORM NIGHT, STORM DAY, STORM MIDNIGHT, STORM MATRIX, STORM CYBERPUNK, STORM FANTASY, STORM WARHAMMER 40K) и 100% локализация интерфейса на 6 языков (русский, английский, немецкий, французский, китайский, японский).

## Поддерживаемые платформы и форматы

- **Windows 10 / Windows 11 (x64)**: нативное настольное приложение `StormRemoteControl` на базе WinUI 3, Windows App SDK и аппаратного кодирования NVENC / AMF / QSV.
- **Windows 10 / Windows 11 (ARM64) и сигнальный узел**: поддержка архитектуры ARM64 для клиентских подключений, а также сервер сигнализации `StormSignalingServer` и сценарии установки из каталога `Installer`.

## Установка и запуск

- **Готовый установщик и портативная сборка**: скачайте инсталлятор `*Setup.exe` или портативный архив `*Portable.zip` (`.zip`) из раздела Releases.
- **Быстрое подключение по ID**: запустите приложение, скопируйте свой 9-значный уникальный ID и передайте его партнёру или введите ID удалённого ПК в поле «Удаленное управление».
- **Сборка и запуск из исходного кода**: соберите проекты `StormRemoteControl` и `StormSignalingServer` на базе .NET SDK с помощью сценариев репозитория (`build_installer.bat`, `test.ps1`).

## Благодарности

- **Программы и утилиты**: команда Microsoft .NET и Windows App SDK - за высокопроизводительную среду исполнения и современный UI-фреймворк WinUI 3.
- **Технологии и библиотеки**: разработчики библиотеки Win2D - за аппаратный графический рендеринг видеопотока, а также авторы алгоритмов аппаратного кодирования Media Foundation (NVENC / AMF / QSV).
- **Форматы и сервисы**: рабочая группа IETF (RFC 5389 / STUN) - за открытые спецификации протоколов обхода NAT, а также стандарты криптографии AES-256-GCM, ECDH P-256 и HMAC-SHA256.
- **Дизайн-система и экосистема**: STORM SOFT - за фирменную систему оформления с 8 темами, объёмный 3D-интерфейс и интеграцию компонентов StormRemoteControl и StormSignalingServer.

## Локализация и описание на 16 языках

<details>
<summary><strong>Deutsch</strong></summary>

<div>

**Leistungsstarke Windows-Software fuer sicheren Fernzugriff, Desktop-Steuerung und Dateiaustausch ueber direkte P2P-Verbindungen.**

- Hochaufloesender Remote-Desktop-Stream mit bis zu 144 FPS, adaptiver Bitrate und Kachel-JPEG-Deltakompression.
- Zweifenster-Dateimanager fuer schnelle Uebertragung und Verwaltung von Dateien mit Tastenkuerzel-Unterstuetzung.
- Ende-zu-Ende-Verschluesselung per AES-256-GCM, ECDH P-256 Schluesselaustausch und HMAC-SHA256 Authentifizierung.
- Integrierter sicherer Chat, Echtzeit-Zwischenablagesynchronisation und Weiterleitung von Systemkombinationen wie Ctrl+Alt+Del.
- Dreidimensionale WinUI 3 Oberflaeche mit 8 sofort umschaltbaren Designs und 6 Oberflaechensprachen.

Laden Sie *Setup.exe oder das portable *.zip Archiv aus Releases herunter, starten Sie die App und teilen Sie Ihre 9-stellige ID zur Verbindung.

</div>

</details>

<details>
<summary><strong>English</strong></summary>

<div>

**High-performance Windows software for secure remote desktop access, screen streaming, and two-way file transfer over direct P2P channels.**

- High-definition remote desktop streaming up to 144 FPS with adaptive bitrate and hardware encoding (NVENC / AMF / QSV).
- Dual-pane file manager for fast copying, moving, and remote file management with keyboard shortcut support.
- End-to-end encrypted sessions using AES-256-GCM, ECDH P-256 key exchange, and HMAC-SHA256 authentication.
- Built-in secure chat, real-time clipboard sync, and direct forwarding of system shortcuts like Ctrl+Alt+Del and Alt+Tab.
- Tactile 3D WinUI 3 interface featuring 8 instant visual themes and full localization in 6 languages.

Download the *Setup.exe installer or portable *.zip archive from Releases, launch the app, and share your 9-digit ID to connect.

</div>

</details>

<details>
<summary><strong>Español</strong></summary>

<div>

**Suite de alto rendimiento para acceso remoto seguro, control de escritorio y transferencia de archivos en Windows por canal P2P directo.**

- Escritorio remoto de alta definición hasta 144 FPS con tasa de bits adaptativa y codificación por hardware.
- Administrador de archivos de doble panel para copiar y gestionar archivos entre equipos con atajos de teclado.
- Cifrado de extremo a extremo con AES-256-GCM, intercambio de claves ECDH P-256 y autenticación HMAC-SHA256.
- Chat seguro integrado, sincronización de portapapeles en tiempo real y envío de combinaciones como Ctrl+Alt+Del.
- Interfaz 3D WinUI 3 con 8 temas visuales instantáneos y localización completa en 6 idiomas.

Descarga el instalador *Setup.exe o el archivo portable *.zip desde Releases, ejecuta la aplicación y comparte tu ID de 9 dígitos para conectar.

</div>

</details>

<details>
<summary><strong>Français</strong></summary>

<div>

**Suite Windows haute performance pour l'accès à distance sécurisé, le contrôle du bureau et le transfert de fichiers en P2P direct.**

- Diffusion de bureau à distance haute définition jusqu'à 144 FPS avec débit adaptatif et encodage matériel.
- Gestionnaire de fichiers à double panneau pour transférer et gérer rapidement vos fichiers avec raccourcis clavier.
- Chiffrement de bout en bout AES-256-GCM avec échange de clés ECDH P-256 et authentification HMAC-SHA256.
- Messagerie sécurisée intégrée, synchronisation du presse-papiers en temps réel et envoi de Ctrl+Alt+Del ou Alt+Tab.
- Interface 3D WinUI 3 tactile offrant 8 thèmes visuels instantanés et 6 langues complètes.

Téléchargez l'installateur *Setup.exe ou l'archive portable *.zip depuis Releases, lancez l'application et partagez votre ID à 9 chiffres.

</div>

</details>

<details>
<summary><strong>Italiano</strong></summary>

<div>

**Suite Windows ad alte prestazioni per accesso remoto sicuro, controllo del desktop e trasferimento file su canale P2P diretto.**

- Streaming del desktop remoto ad alta definizione fino a 144 FPS con bitrate adattivo e codifica hardware.
- Gestore file a doppio pannello per trasferire e organizzare rapidamente file tra PC con scorciatoie da tastiera.
- Crittografia end-to-end AES-256-GCM con scambio chiavi ECDH P-256 e autenticazione HMAC-SHA256.
- Chat sicura integrata, sincronizzazione degli appunti in tempo reale e invio di combinazioni come Ctrl+Alt+Del.
- Interfaccia 3D WinUI 3 con 8 temi visivi istantanei e localizzazione completa in 6 lingue.

Scarica il programma di installazione *Setup.exe o l'archivio portatile *.zip da Releases, avvia l'app e condividi il tuo ID a 9 cifre.

</div>

</details>

<details>
<summary><strong>Português (Brasil)</strong></summary>

<div>

**Software Windows de alto desempenho para acesso remoto seguro, controle de área de trabalho e transferência de arquivos via P2P direto.**

- Transmissão de área de trabalho remota em alta definição até 144 FPS com bitrate adaptativo e codificação por hardware.
- Gerenciador de arquivos de painel duplo para copiar e gerenciar arquivos entre computadores com atalhos de teclado.
- Criptografia ponta a ponta AES-256-GCM, troca de chaves ECDH P-256 e autenticação HMAC-SHA256.
- Chat seguro integrado, sincronização de área de transferência em tempo real e envio de teclas como Ctrl+Alt+Del.
- Interface 3D WinUI 3 com 8 temas visuais instantâneos e localização completa em 6 idiomas.

Baixe o instalador *Setup.exe ou o arquivo portátil *.zip em Releases, execute o programa e compartilhe seu ID de 9 dígitos para conectar.

</div>

</details>

<details>
<summary><strong>Tiếng Việt</strong></summary>

<div>

**Phần mềm hiệu năng cao trên Windows cho phép truy cập từ xa bảo mật, điều khiển màn hình và truyền tệp hai chiều qua kênh P2P trực tiếp.**

- Truyền hình ảnh màn hình từ xa độ nét cao lên đến 144 FPS với bitrate thích ứng và mã hóa phần cứng.
- Trình quản lý tệp hai khung giúp sao chép và quản lý tệp nhanh chóng giữa hai máy tính bằng phím tắt.
- Mã hóa đầu cuối AES-256-GCM với trao đổi khóa ECDH P-256 và xác thực HMAC-SHA256.
- Tích hợp trò chuyện bảo mật, đồng bộ khay nhớ tạm theo thời gian thực và truyền phím hệ thống như Ctrl+Alt+Del.
- Giao diện 3D WinUI 3 hỗ trợ chuyển nhanh 8 chủ đề và đầy đủ 6 ngôn ngữ giao diện.

Tải bộ cài *Setup.exe hoặc bản di động *.zip từ Releases, mở ứng dụng và chia sẻ mã ID 9 chữ số để kết nối.

</div>

</details>

<details>
<summary><strong>Беларуская</strong></summary>

<div>

**Высокапрадукцыйны комплекс для абароненага аддаленага доступу, кіравання працоўным сталом і абмену файламі на Windows праз прамы P2P-канал.**

- Плыўная трансляцыя аддаленага працоўнага стала да 144 FPS з адаптыўным бітрэйтам і тайлавай дэльта-кампрэсіяй.
- Двухакновы файлавы менеджар для хуткага капіравання і кіравання файламі паміж ПК з падтрымкай гарачых клавіш.
- Скразное шыфраванне AES-256-GCM, абмен ключамі ECDH P-256 і аўтэнтыфікацыя HMAC-SHA256.
- Убудаваны абаронены чат, сінхранізацыя буфера абмену і перадача сістэмных камбінацый (Ctrl+Alt+Del, Alt+Tab, Win).
- Аб'ёмны 3D-інтэрфейс на базе WinUI 3 з падтрымкай 8 візуальных тэм і 6 моў.

Спампуйце ўсталёўшчык *Setup.exe або партатыўны архіў *.zip з раздзела Releases, запусціце праграму і абмяняйцеся 9-значным ID для падключэння.

</div>

</details>

<details>
<summary><strong>Русский</strong></summary>

<div>

**Высокопроизводительный программный комплекс для защищённого удалённого доступа, трансляции экрана и двусторонней передачи файлов на Windows по прямому P2P-каналу.**

- Удалённый рабочий стол высокой чёткости до 144 FPS с адаптивным битрейтом, минимальной задержкой и аппаратным кодированием.
- Двухоконный файловый менеджер для быстрого копирования и управления файлами между ПК с поддержкой горячих клавиш.
- Сквозное шифрование трафика AES-256-GCM с обменом ключами ECDH P-256 и аутентификацией HMAC-SHA256.
- Встроенный защищённый чат, синхронизация буфера обмена и прямая передача системных комбинаций Ctrl+Alt+Del, Alt+Tab, Win.
- Объёмный 3D-интерфейс на базе WinUI 3 с мгновенным переключением 8 тем оформления и поддержкой 6 языков.

Скачайте установщик *Setup.exe или портативный архив *.zip из раздела Releases, запустите приложение и передайте свой 9-значный ID партнёру.

</div>

</details>

<details>
<summary><strong>Українська</strong></summary>

<div>

**Високопродуктивний програмний комплекс для захищеного віддаленого доступу, керування робочим столом і передачі файлів на Windows через прямий P2P-канал.**

- Плавна трансляція віддаленого робочого стола до 144 FPS з адаптивним бітрейтом і мінімальною затримкою.
- Двопанельний файловий менеджер для швидкого копіювання та керування файлами між ПК із підтримкою гарячих клавіш.
- Наскрізне шифрування AES-256-GCM, обмін ключами ECDH P-256 та автентифікація HMAC-SHA256.
- Вбудований захищений чат, синхронізація буфера обміну та передача системних комбінацій Ctrl+Alt+Del, Alt+Tab, Win.
- Об'ємний 3D-інтерфейс на базі WinUI 3 із миттєвим перемиканням 8 візуальних тем і підтримкою 6 мов.

Завантажте інсталятор *Setup.exe або портативний архів *.zip із розділу Releases, запустіть програму та передайте свій 9-значний ID для підключення.

</div>

</details>

<details>
<summary><strong>اردو</strong></summary>

<div dir="rtl">

**براہ راست P2P چینل کے ذریعے Windows پر محفوظ ریموٹ رسائی، ڈیسک ٹاپ کنٹرول اور فائل ٹرانسفر کے لیے اعلی کارکردگی کا حامل سافٹ ویئر۔**

- ایڈاپٹو بٹ ریٹ اور کم تاخیر کے ساتھ 144 FPS تک ہائی ڈیفینیشن ریموٹ ڈیسک ٹاپ اسٹریمنگ۔
- کی بورڈ شارٹ کٹس کے ساتھ مقامی اور ریموٹ پی سی کے درمیان تیز فائل منتقلی کے لیے دو طرفہ فائل مینیجر۔
- ECDH P-256 کلیدی تبادلے اور HMAC-SHA256 توثیق کے ساتھ اینڈ ٹو اینڈ AES-256-GCM انکرپشن۔
- بلٹ ان محفوظ چیٹ، فوری کلپ بورڈ سنک اور Ctrl+Alt+Del جیسے سسٹم شارٹ کٹس کی براہ راست منتقلی۔
- 8 بصری تھیمز اور 6 زبانوں کی مکمل سپورٹ کے ساتھ 3D WinUI 3 انٹرفیس۔

Releases سے *Setup.exe انسٹالر یا پورٹیبل *.zip آرکائیو ڈاؤن لوڈ کریں، ایپ چلائیں اور کنیکٹ ہونے کے لیے اپنی 9 ہندسوں کی ID شیئر کریں۔

</div>

</details>

<details>
<summary><strong>العربية</strong></summary>

<div dir="rtl">

**مجموعة برمجية عالية الأداء للوصول الآمن عن بعد والتحكم بسطح المكتب ونقل الملفات على نظام Windows عبر اتصال P2P مباشر.**

- بث سطح المكتب البعيد بدقة عالية حتى 144 إطارا في الثانية مع معدل بت متكيف وزمن تأخير منخفض.
- نقل وإدارة الملفات عبر مدير ملفات ثنائي النوافذ مع دعم اختصارات لوحة المفاتيح.
- تشفير شامل للجلسة عبر AES-256-GCM وتبادل مفاتيح ECDH P-256 ومصادقة HMAC-SHA256.
- دردشة نصية مدمجة ومزامنة فورية للحافظة وتمرير اختصارات النظام مثل Ctrl+Alt+Del.
- واجهة WinUI 3 ثلاثية الأبعاد تدعم 8 سمات بصرية و6 لغات.

قم بتنزيل مثبت *Setup.exe أو الأرشيف المحمول *.zip من Releases، ثم شغل البرنامج وشارك معرفك المكون من 9 أرقام للاتصال.

</div>

</details>

<details>
<summary><strong>हिन्दी</strong></summary>

<div>

**सीधे P2P चैनल के माध्यम से Windows पर सुरक्षित रिमोट एक्सेस, डेस्कटॉप नियंत्रण और फाइल ट्रांसफर के लिए उच्च-प्रदर्शन सॉफ्टवेयर।**

- एडैप्टिव बिटरेट और न्यूनतम लेटेंसी के साथ 144 FPS तक हाई-डेफिनिशन रिमोट डेस्कटॉप स्ट्रीमिंग।
- कीबोर्ड शॉर्टकट सपोर्ट के साथ लोकल और रिमोट पीसी के बीच तेज फाइल ट्रांसफर के लिए डुअल-पेन फाइल मैनेजर।
- ECDH P-256 की एक्सचेंज और HMAC-SHA256 प्रमाणीकरण के साथ एंड-टू-एंड AES-256-GCM एन्क्रिप्शन।
- अंतर्निर्मित सुरक्षित चैट, रियल-टाइम क्लिपबोर्ड सिंक और Ctrl+Alt+Del जैसे सिस्टम शॉर्टकट का सीधा इनपुट।
- 8 विजुअल थीम और 6 भाषाओं के पूर्ण समर्थन वाला टैक्टाइल 3D WinUI 3 इंटरफेस।

Releases से *Setup.exe इंस्टॉलर या पोर्टेबल *.zip आर्काइव डाउनलोड करें, ऐप चलाएं और कनेक्ट करने के लिए अपनी 9-अंकीय ID साझा करें।

</div>

</details>

<details>
<summary><strong>বাংলা</strong></summary>

<div>

**সরাসরি P2P চ্যানেলের মাধ্যমে Windows-এ নিরাপদ রিমোট অ্যাক্সেস, ডেস্কটপ নিয়ন্ত্রণ ও ফাইল স্থানান্তরের জন্য উচ্চ-ক্ষমতাসম্পন্ন সফটওয়্যার।**

- অ্যাডাপটিভ বিটরেট এবং ন্যূনতম ল্যাটেন্সিসহ 144 FPS পর্যন্ত হাই-ডেফিনিশন রিমোট ডেস্কটপ স্ট্রিমিং।
- কিবোর্ড শর্টকাট সমর্থনসহ লোকাল ও রিমোট পিসির মধ্যে দ্রুত ফাইল স্থানান্তরের জন্য ডুয়াল-পেন ফাইল ম্যানেজার।
- ECDH P-256 কি এক্সচেঞ্জ ও HMAC-SHA256 অথেনটিকেশনসহ এন্ড-টু-এন্ড AES-256-GCM এনক্রিপশন।
- বিল্ট-ইন সুরক্ষিত চ্যাট, রিয়েল-টাইম ক্লিপবোর্ড সিঙ্ক এবং Ctrl+Alt+Del ও Alt+Tab এর মতো সিস্টেম শর্টকাট ইনপুট।
- 8টি ভিজ্যুয়াল থিম ও 6টি ভাষার সমর্থনসহ ট্যাকটাইল 3D WinUI 3 ইন্টারফেস।

Releases থেকে *Setup.exe ইনস্টলার বা পোর্টেবল *.zip আর্কাইভ ডাউনলোড করে অ্যাপটি চালু করুন এবং সংযোগ করতে আপনার 9-ডিজিটের ID শেয়ার করুন।

</div>

</details>

<details>
<summary><strong>日本語</strong></summary>

<div>

**直接P2P通信によりWindows間で安全なリモートデスクトップ操作、画面共有、双方向ファイル転送を行う高性能ソフトウェアです。**

- 適応型ビットレートとハードウェアエンコード(NVENC / AMF / QSV)により最大144 FPSの滑らかなリモートデスクトップ配信を実現。
- ショートカットキー対応の2画面ファイルマネージャーでローカルPCとリモートPC間のファイル操作を高速化。
- AES-256-GCM暗号化、ECDH P-256鍵交換、HMAC-SHA256認証によるエンドツーエンドの通信保護。
- 内蔵セキュアチャット、リアルタイムクリップボード同期、Ctrl+Alt+Delなどのシステムキー送信に対応。
- 8種類のビジュアルテーマと6言語ローカライズを備えた立体3DデザインのWinUI 3インターフェース。

Releasesから*Setup.exeインストーラーまたはポータブル版*.zipをダウンロードして起動し、9桁のIDを共有して接続します。

</div>

</details>

<details>
<summary><strong>简体中文</strong></summary>

<div>

**基于直接 P2P 通道的高性能 Windows 远程控制套件，提供安全桌面操控、高清屏幕传输与双向文件管理。**

- 最高支持 144 FPS 的高清远程桌面传输，具备自适应码率、低延迟以及硬件编码能力。
- 双窗口文件管理器支持快捷键操作，可在本地与远程电脑之间高速复制和管理文件。
- 采用 AES-256-GCM 端到端加密、ECDH P-256 密钥交换与 HMAC-SHA256 身份校验保障会话安全。
- 内置安全聊天、实时剪贴板同步，并支持直接发送 Ctrl+Alt+Del、Alt+Tab 与 Win 组合键。
- 基于 WinUI 3 的立体 3D 界面，支持 8 套主题即时切换与 6 种界面语言完整本地化。

从 Releases 下载 *Setup.exe 安装包或 *.zip 便携压缩包，运行程序并分享您的 9 位唯一 ID 即可建立连接。

</div>

</details>
