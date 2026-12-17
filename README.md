# Lord Mina Ehab Victor - Fixed RTL/LTR & Full Text Futuristic WPF UI
$ErrorActionPreference = 'Stop'

$me = [Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()
if (-not $me.IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)) {
    if ($PSCommandPath -and (Test-Path$PSCommandPath)) {
        try {
            Start-Process powershell.exe -ArgumentList "-NoProfile -ExecutionPolicy Bypass -File `"$PSCommandPath`"" -Verb RunAs | Out-Null
        } catch {
            Write-Warning "Administrator elevation was cancelled: $_"
        }
    } else {
        Write-Warning "Please run PowerShell as Administrator."
    }
    exit
}

Add-Type -AssemblyName PresentationFramework, PresentationCore, WindowsBase

$dir = "$env:ProgramData\MinaTweaks"
New-Item $dir -ItemType Directory -Force \vert{} Out-Null$bakFile = "$dir\backup-$env:USERNAME.json"
$bak = @{}
if (Test-Path $bakFile) {
    try {
        (Get-Content $bakFile -Raw \vert{} ConvertFrom-Json).PSObject.Properties \vert{} ForEach-Object {$bak[$_.Name] =$_.Value
        }
    } catch {
        $bak = @{}
    }
}

function Save-Backup {
    $bak \vert{} ConvertTo-Json -Depth 6 \vert{} Set-Content$bakFile -Encoding UTF8
}

function Get-ActivePowerGuid {
    $out = powercfg /getactivescheme
    $m = [regex]::Match("$out", '[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}')
    if (-not $m.Success) { throw "Could not read active power scheme." }
    return $m.Value
}

$cv    = 'HKCU:\Software\Microsoft\Windows\CurrentVersion'
$ex    = "$cv\Explorer\Advanced"
$cdm   = "$cv\ContentDeliveryManager"
$pu    = 'HKCU:\Software\Policies\Microsoft\Windows'$pm    = 'HKLM:\SOFTWARE\Policies\Microsoft\Windows'
$mouse = 'HKCU:\Control Panel\Mouse'$tweaks = New-Object System.Collections.ArrayList

function Add-T($catAr,$catEn, $lvl,$nAr, $nEn,$dAr, $dEn,$spec) {
    $spec.C_Ar =$catAr
    $spec.C_En =$catEn
    $spec.L    =$lvl
    $spec.N_Ar =$nAr
    $spec.N_En =$nEn
    $spec.D_Ar =$dAr
    $spec.D_En =$dEn
    $spec.On   =$false
    [void]$tweaks.Add($spec)
}

Add-T 'المعالج وكارت الشاشة' 'CPU & GPU' 2 'فعّل جدولة GPU العتادية (HAGS)' 'Enable Hardware GPU Scheduling' `
    'ينقل جدولة ذاكرة كارت الشاشة إلى الـ GPU نفسه لتقليل الكمون في الكروت المدعومة (يتطلب Restart).' `
    'Offloads GPU memory scheduling to supported GPUs to reduce latency (requires restart).' `
    @{R=@(,@('HKLM:\SYSTEM\CurrentControlSet\Control\GraphicsDrivers','HwSchMode',2))}

Add-T 'المعالج وكارت الشاشة' 'CPU & GPU' 1 'شغّل وضع الألعاب (Game Mode)' 'Enable Windows Game Mode' `
    'يمنح اللعبة النشطة أولوية أفضل في موارد المعالج وكارت الشاشة ويقلل مقاطعات الخلفية.' `
    'Prioritizes CPU and GPU resources for the active game and reduces background interruptions.' `
    @{R=@(,@('HKCU:\Software\Microsoft\GameBar','AutoGameModeEnabled',1))}

Add-T 'المعالج وكارت الشاشة' 'CPU & GPU' 1 'اقفل تسجيل الألعاب في الخلفية (Game DVR)' 'Disable Background Game DVR' `
    'يوقف التسجيل والالتقاط المستمر في الخلفية لتقليل استهلاك الرام وتذبذب الفريمات (FPS).' `
    'Turns off background game capture to save RAM and reduce frame-time spikes.' `
    @{R=@(@('HKCU:\System\GameConfigStore','GameDVR_Enabled',0), @("$cv\GameDVR",'AppCaptureEnabled',0))}

Add-T 'المعالج وكارت الشاشة' 'CPU & GPU' 2 'خطة طاقة الأداء العالي (High Performance)' 'High Performance Power Plan' `
    'يحوّل خطة الطاقة لأقصى أداء (على اللابتوب يرفع الحرارة ويزيد استهلاك البطارية؛ قابل للتراجع).' `
    'Switches active power plan to High Performance (higher heat/battery drain on laptops; reversible).' `
    @{P='HighPerf'}

Add-T 'المعالج وكارت الشاشة' 'CPU & GPU' 2 'ثبّت تفعيل أنوية المعالج (Unpark CPU Cores)' 'Unpark CPU Cores (Min Cores = 100%)' `
    'يمنع إيقاف أنوية المعالج مؤقتاً أثناء الضغط لتقليل تذبذب الاستجابة (قابل للتراجع).' `
    'Prevents CPU core parking under load for steadier responsiveness (reversible).' `
    @{P='UnparkCPU'}

Add-T 'المعالج وكارت الشاشة' 'CPU & GPU' 3 'عطّل Boost المعالج لتقليل الحرارة' 'Disable CPU Turbo Boost (Cooler Mode)' `
    'يمنع المعالج من رفع التردد فوق الأساسي لتقليل الحرارة (يقلل أقصى سرعة في المهام الثقيلة؛ قابل للتراجع).' `
    'Disables processor performance boost to lower temperatures (reduces peak speed; reversible).' `
    @{P='NoBoost'}

Add-T 'المعالج وكارت الشاشة' 'CPU & GPU' 3 'عطّل Multiplane Overlay (MPO)' 'Disable Multiplane Overlay (MPO)' `
    'يعطّل MPO لحل مشاكل الشاشة السوداء أو الوميض أو تقطيع العرض في بعض كروت الشاشة (قابل للتراجع).' `
    'Disables MPO to fix black screens, flicker, or display stutter on certain GPUs (reversible).' `
    @{R=@(,@('HKLM:\SOFTWARE\Microsoft\Windows\Dwm','OverlayTestMode',5))}

Add-T 'الألعاب والشبكة' 'Gaming & Network' 2 'اقفل تسارع الماوس (Mouse Acceleration)' 'Disable Mouse Acceleration (1:1)' `
    'يجعل حركة المؤشر 1:1 مع حركة يدك بدقة أعلى في التصويب (يفضل عمل Sign out بعدها).' `
    'Enforces 1:1 mouse movement without acceleration (sign out to apply fully).' `
    @{R=@(@($mouse,'MouseSpeed','0'), @($mouse,'MouseThreshold1','0'), @($mouse,'MouseThreshold2','0'))}

Add-T 'الألعاب والشبكة' 'Gaming & Network' 2 'قلل تأخير حزم الشبكة (TcpNoDelay)' 'Reduce Network Packet Delay (Nagle)' `
    'يقلل تأخير إرسال الحزم الصغيرة عبر كروت الشبكة لتحسين استجابة الألعاب الأونلاين (قابل للتراجع).' `
    'Reduces small packet batching delay on network interfaces for lower online latency (reversible).' `
    @{NetTune=$true}

Add-T 'الألعاب والشبكة' 'Gaming & Network' 2 'عطّل IPv6 بالكامل' 'Disable IPv6' `
    'يعطّل بروتوكول IPv6 على محولات الشبكة (قد يؤثر على بعض الشبكات أو الخدمات؛ قابل للتراجع).' `
    'Disables IPv6 on network adapters (may affect certain networks/services; reversible).' `
    @{R=@(,@('HKLM:\SYSTEM\CurrentControlSet\Services\Tcpip6\Parameters','DisabledComponents',255))}

Add-T 'الألعاب والشبكة' 'Gaming & Network' 1 'فضّل IPv4 على IPv6' 'Prefer IPv4 over IPv6' `
    'يجعل النظام يفضّل IPv4 في الاتصالات مع الحفاظ على دعم IPv6 (قابل للتراجع).' `
    'Prefers IPv4 connections while keeping IPv6 support enabled (reversible).' `
    @{R=@(,@('HKLM:\SYSTEM\CurrentControlSet\Services\Tcpip6\Parameters','DisabledComponents',32))}

Add-T 'الألعاب والشبكة' 'Gaming & Network' 2 'عطّل Teredo Tunneling' 'Disable Teredo' `
    'يعطّل واجهة Teredo للشبكات إذا لم تكن بحاجة إليها (قابل للتراجع).' `
    'Disables Teredo network tunneling interface if unneeded (reversible).' `
    @{A={ netsh interface teredo set state disabled | Out-Null }}

Add-T 'الألعاب والشبكة' 'Gaming & Network' 1 'امسح كاش الـ DNS فوراً' 'Flush DNS Resolver Cache' `
    'يمسح ذاكرة أسماء المواقع المؤقتة لحل بعض مشاكل الاتصال أو تغيّر إعدادات DNS.' `
    'Clears DNS cache to resolve stale lookups or network routing glitches.' `
    @{A={ ipconfig /flushdns | Out-Null }}

Add-T 'الخصوصية' 'Privacy' 1 'اقفل الإعلانات اللي بتتبعك' 'Disable Advertising ID' `
    'يمنع التطبيقات من استخدام رقمك الإعلاني لعرض إعلانات موجهة بناءً على نشاطك.' `
    'Prevents apps from using your advertising ID for cross-app tracking and targeted ads.' `
    @{R=@(,@("$cv\AdvertisingInfo",'Enabled',0))}

Add-T 'الخصوصية' 'Privacy' 1 'قلل بيانات التشخيص والـ Telemetry' 'Reduce Telemetry & DiagTrack' `
    'يقلل البيانات المرسلة لمايكروسوفت ويعطّل خدمات تتبع التشخيص (DiagTrack و dmwappushservice).' `
    'Reduces diagnostic telemetry sent to Microsoft and disables DiagTrack and dmwappushservice.' `
    @{R=@(,@("$pm\DataCollection",'AllowTelemetry',0)); S=@('DiagTrack','dmwappushservice')}

Add-T 'الخصوصية' 'Privacy' 1 'اقفل سجل النشاط والـ Timeline' 'Disable Activity History' `
    'يمنع ويندوز من تسجيل ومزامنة سجل فتح الملفات والتطبيقات والأنشطة.' `
    'Stops Windows from recording and syncing your activity timeline.' `
    @{R=@(,@("$pm\System",'PublishUserActivities',0))}

Add-T 'الخصوصية' 'Privacy' 2 'اقفل تحديد الموقع الجغرافي' 'Disable Location Tracking' `
    'يمنع التطبيقات من الوصول لموقعك الجغرافي (قد يؤثر على تطبيقات الطقس والخرائط).' `
    'Blocks apps and services from accessing location data (may affect Maps and Weather).' `
    @{R=@(,@("$pm\LocationAndSensors",'DisableLocation',1))}

Add-T 'الخصوصية' 'Privacy' 1 'اقفل التجارب المخصصة وإرسال الكتابة' 'Disable Tailored Tips & Typing Telemetry' `
    'يمنع استخدام بياناتك لتخصيص الاقتراحات أو إرسال بيانات الكتابة والـ Inking لمايكروسوفت.' `
    'Disables tailored experiences and blocks typing/inking telemetry.' `
    @{R=@(@("$cv\Privacy",'TailoredExperiencesWithDiagnosticDataEnabled',0), @('HKCU:\Software\Microsoft\Input\TIPC','Enabled',0))}

Add-T 'الخصوصية' 'Privacy' 2 'امنع برامج Companion للأجهزة' 'Prevent Device Companion Apps' `
    'يمنع ويندوز من تحميل تطبيقات مرافقة للأجهزة المتصلة تلقائياً.' `
    'Prevents Windows from automatically acquiring companion apps for connected devices.' `
    @{R=@(,@("$pm\DeviceInstall\Restrictions",'PreventDeviceMetadataFromNetwork',1))}

Add-T 'الخصوصية' 'Privacy' 3 'عطّل Windows Platform Binary Table (WPBT)' 'Disable WPBT Execution' `
    'يمنع تنفيذ ملفات ثنائية يمررها المصنّع عبر جدول WPBT في البايوس/النظام (حذر).' `
    'Prevents execution of manufacturer binaries delivered via WPBT (caution).' `
    @{R=@(,@('HKLM:\SYSTEM\CurrentControlSet\Control\Session Manager','DisableWpbtExecution',1))}

Add-T 'الإعلانات والإزعاج' 'Ads & Clutter' 1 'شيل نتايج النت من قايمة Start' 'Disable Web Search in Start' `
    'يجعل بحث قائمة Start يعرض ملفاتك وبرامجك المحلية فقط بسرعة أكبر.' `
    'Keeps Start search focused on local files and apps without web suggestions.' `
    @{R=@(@("$pu\Explorer",'DisableSearchBoxSuggestions',1), @('HKCU:\Software\Policies\Microsoft\Windows\Explorer','DisableSearchBoxSuggestions',1))}

Add-T 'الإعلانات والإزعاج' 'Ads & Clutter' 1 'اقفل البرامج المقترحة وإعلانات القفل' 'Block Suggested Apps & Lock Screen Ads' `
    'يمنع التثبيت الصامت للبرامج المقترحة ويزيل إعلانات شاشة القفل ورسائل مزامنة Explorer.' `
    'Blocks silent suggested app installs, lock screen promos, and Explorer sync ads.' `
    @{R=@(@($cdm,'SilentInstalledAppsEnabled',0), @($cdm,'SystemPaneSuggestionsEnabled',0), @($cdm,'SubscribedContent-338389Enabled',0), @($cdm,'RotatingLockScreenOverlayEnabled',0), @($cdm,'SubscribedContent-338387Enabled',0), @($ex,'ShowSyncProviderNotifications',0))}

Add-T 'الإعلانات والإزعاج' 'Ads & Clutter' 1 'اقفل اقتراحات بحث Microsoft Store' 'Disable Store Recommended Search' `
    'يمنع عرض نتائج البحث المقترحة من Microsoft Store داخل البحث.' `
    'Disables recommended search results from Microsoft Store.' `
    @{R=@(,@("$pm\Explorer",'DisableStoreSearchResults',1))}

Add-T 'الإعلانات والإزعاج' 'Ads & Clutter' 1 'عطّل ConsumerFeatures' 'Disable Consumer Features' `
    'يمنع مايكروسوفت من تثبيت أو اقتراح محتوى استهلاكي تلقائياً في النظام.' `
    'Prevents Windows from installing or suggesting consumer content automatically.' `
    @{R=@(,@("$pm\CloudContent",'DisableWindowsConsumerFeatures',1))}

Add-T 'الإعلانات والإزعاج' 'Ads & Clutter' 1 'اقفل شاشة "كمّل إعداد جهازك"' 'Disable Post-Update OOBE Prompts' `
    'يمنع ظهور شاشة استكمال الإعداد المزعجة بعد تحديثات ويندوز.' `
    'Prevents finish-setup prompts after Windows updates.' `
    @{R=@(,@("$cv\UserProfileEngagement",'ScoobeSystemSettingEnabled',0))}

Add-T 'الشكل والأداء' 'UI & Performance' 1 'اقفل الـ Widgets وقلل الحركات والشفافية' 'Disable Widgets & Reduce Visual Clutter' `
    'يعطّل الـ Widgets ويقلل الحركات والشفافية ويسرّع فتح القوائم وإقلاع برامج Startup.' `
    'Disables Widgets, reduces animations/transparency, speeds up menus, and removes startup delay.' `
    @{R=@(@('HKLM:\SOFTWARE\Policies\Microsoft\Dsh','AllowNewsAndInterests',0), @('HKCU:\Control Panel\Desktop\WindowMetrics','MinAnimate','0'), @($ex,'TaskbarAnimations',0), @("$cv\Themes\Personalize",'EnableTransparency',0), @('HKCU:\Control Panel\Desktop','MenuShowDelay','50'), @("$cv\Explorer\Serialize",'StartupDelayInMSec',0))}

Add-T 'الشكل والأداء' 'UI & Performance' 1 'أظهر امتدادات الملفات وزر End Task' 'Show File Extensions & End Task Button' `
    'يُظهر امتدادات الملفات الحقيقية ويفعّل زر End Task في شريط المهام لإنهاء البرامج المعلقة.' `
    'Shows real file extensions and enables taskbar End Task for hung apps.' `
    @{R=@(@($ex,'HideFileExt',0), @("$ex\AdvancedTaskbarSettings",'TaskbarEndTask',1))}

Add-T 'الشكل والأداء' 'UI & Performance' 2 'أظهر الملفات المخفية أو عطّل برامج الخلفية' 'Show Hidden Files & Disable Background Apps' `
    'يُظهر الملفات المخفية ويعطّل تشغيل تطبيقات الخلفية لتوفير الموارد.' `
    'Shows hidden files and disables background UWP apps to save resources.' `
    @{R=@(@($ex,'Hidden',1), @("$cv\BackgroundAccessApplications",'GlobalUserDisabled',1))}

Add-T 'الشكل والأداء' 'UI & Performance' 2 'قائمة كليك يمين الكلاسيكية (ويندوز 11)' 'Classic Right-Click Context Menu' `
    'يرجّع قائمة كليك يمين الكلاسيكية في ويندوز 11 بدل القائمة المختصرة (يتطلب Restart لـ Explorer).' `
    'Restores classic context menu in Windows 11 (Explorer restart recommended).' `
    @{R=@(,@('HKCU:\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}\InprocServer32','(Default)',''))}

Add-T 'الشكل والأداء' 'UI & Performance' 2 'قائمة Start الكلاسيكية' 'Start Menu Previous Layout' `
    'يضبط تخطيط قائمة Start على العرض الكلاسيكي حسب الإمكان (قابل للتراجع).' `
    'Sets Start menu layout to classic view where supported (reversible).' `
    @{R=@(,@($ex,'Start_Layout',1))}

Add-T 'الشكل والأداء' 'UI & Performance' 2 'عطّل فتح المجلدات التلقائي في Explorer' 'Disable Automatic Folder Discovery' `
    'يمنع Explorer من تخمين نوع كل مجلد تلقائياً لتسريع فتح المجلدات الكبيرة.' `
    'Prevents Explorer from auto-detecting folder types to speed up large folders.' `
    @{R=@(,@("$cv\Policies\Explorer",'NoAutoFolderTypeDiscovery',1))}

Add-T 'الشكل والأداء' 'UI & Performance' 1 'إخفاء Home و Gallery من Explorer' 'Hide Home & Gallery in Explorer' `
    'يخفي قسمي Home و Gallery من شريط التنقل الجانبي في File Explorer.' `
    'Hides Home and Gallery sections from File Explorer navigation pane.' `
    @{R=@(@('HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\Desktop\NameSpace\{f874310e-b6b7-47dc-8bc2-72fd8784471e}','(Default)',''), @('HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\Desktop\NameSpace\{e88865ea-0e1c-4fe2-9075-1713a5356fc1}','(Default)',''))}

Add-T 'الشكل والأداء' 'UI & Performance' 2 'عطّل إشعارات شريط المهام والتقويم' 'Disable System Tray Notifications & Calendar' `
    'يعطّل نافذة الإشعارات والتقويم الجانبية من شريط المهام (قابل للتراجع).' `
    'Disables taskbar notifications and calendar flyout (reversible).' `
    @{R=@(,@("$pu\Explorer",'DisableNotificationCenter',1))}

Add-T 'الشكل والأداء' 'UI & Performance' 2 'تأثيرات بصرية لأفضل أداء' 'Visual Effects - Best Performance' `
    'يضبط مؤثرات النظام البصرية على أفضل أداء لتقليل استهلاك الذاكرة والرسوميات.' `
    'Sets visual effects to Best Performance for lower memory and GPU overhead.' `
    @{R=@(@('HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\VisualEffects','VisualFXSetting',2), @('HKCU:\Control Panel\Desktop','UserPreferencesMask',[byte[]](0x90,0x12,0x01,0x80,0x10,0x00,0x00,0x00)))}

Add-T 'الشكل والأداء' 'UI & Performance' 3 'تعطيل وإزالة Windows AI' 'Disable & Remove Windows AI' `
    'يعطّل ميزات الذكاء الاصطناعي المدمجة في ويندوز (Recall / Copilot / AI features) حسب الإصدار.' `
    'Disables built-in Windows AI features where supported by your build.' `
    @{R=@(@("$pm\Windows\WindowsAI",'DisableAIDataAnalysis',1), @("$pm\Windows\Copilot",'TurnOffCopilot',1))}

Add-T 'الخدمات والمساحة' 'Services & Storage' 1 'عطّل خدمات غير مستخدمة وشارك التحديثات' 'Disable Rare Services & P2P Updates' `
    'يعطّل خدمات Fax و MapsBroker و RetailDemo و RemoteRegistry ويمنع مشاركة التحديثات مع أجهزة أخرى.' `
    'Disables Fax, MapsBroker, RetailDemo, RemoteRegistry and blocks P2P update sharing.' `
    @{R=@(@("$pm\DeliveryOptimization",'DODownloadMode',0), @("$pm\WindowsUpdate\AU",'NoAutoRebootWithLoggedOnUsers',1)); S=@('MapsBroker','Fax','RetailDemo','RemoteRegistry')}

Add-T 'الخدمات والمساحة' 'Services & Storage' 3 'عطّل الطباعة أو فهرسة البحث أو Xbox' 'Disable Spooler / Search Index / Xbox Services' `
    'خيارات متقدمة لإيقاف خدمات الطباعة أو فهرسة البحث أو خدمات Xbox حسب حاجتك فقط.' `
    'Advanced toggles to disable Print Spooler, Windows Search indexing, or Xbox services.' `
    @{S=@('Spooler','WSearch','XblAuthManager','XblGameSave','XboxNetApiSvc')}

Add-T 'الخدمات والمساحة' 'Services & Storage' 3 'عطّل Hibernation لتوفير مساحة القرص' 'Disable Hibernation (Free Disk Space)' `
    'يوقف ميزة السبات (Hibernate) لتوفير مساحة ملف hiberfil.sys (قابل للتراجع).' `
    'Disables hibernation to reclaim hiberfil.sys disk space (reversible).' `
    @{Hib=$true}

Add-T 'الخدمات والمساحة' 'Services & Storage' 2 'عطّل Storage Sense' 'Disable Storage Sense' `
    'يوقف التنظيف التلقائي للمساحة عبر Storage Sense (قابل للتراجع).' `
    'Disables automatic Storage Sense cleanup (reversible).' `
    @{R=@(,@("$cv\StorageSense\Parameters\StoragePolicy",'01',0))}

Add-T 'الخدمات والمساحة' 'Services & Storage' 3 'عطّل تقسيم svchost.exe' 'Disable svchost Splitting' `
    'يجمّع خدمات svchost في عملية واحدة حسب حد الذاكرة (قد يؤثر على استقرار بعض الخدمات).' `
    'Groups svchost services together based on memory threshold (may affect service isolation).' `
    @{R=@(,@('HKLM:\SYSTEM\CurrentControlSet\Control','SvcHostSplitThresholdInKB',0xffffffff))}

Add-T 'الإصلاحات واللوحات' 'Fixes & Panels' 1 'إنشاء نقطة استعادة للنظام' 'Create System Restore Point' `
    'ينشئ نقطة استعادة جديدة باسم MinaTweaks قبل إجراء تغييرات كبيرة.' `
    'Creates a new system restore point named MinaTweaks.'
