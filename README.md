# Lord Mina Ehab Victor - Clean Stable WPF UI (Windows PowerShell 5.1)
$ErrorActionPreference = 'Stop'

# 1. Administrator Elevation
$me = [Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()
if (-not $me.IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)) {
    if ($PSCommandPath -and (Test-Path $PSCommandPath)) {
        try {
            Start-Process powershell.exe -ArgumentList "-NoProfile -ExecutionPolicy Bypass -File `"$PSCommandPath`"" -Verb RunAs | Out-Null
        } catch {
            Write-Warning "Elevation cancelled: $_"
        }
    } else {
        Write-Warning "Run PowerShell as Administrator."
    }
    exit
}

Add-Type -AssemblyName PresentationFramework, PresentationCore, WindowsBase

# 2. Backup Setup
$dir = "$env:ProgramData\MinaTweaks"
New-Item $dir -ItemType Directory -Force | Out-Null
$bakFile = "$dir\backup-$env:USERNAME.json"
$bak = @{}
if (Test-Path $bakFile) {
    try {
        (Get-Content $bakFile -Raw | ConvertFrom-Json).PSObject.Properties | ForEach-Object {
            $bak[$_.Name] = $_.Value
        }
    } catch { $bak = @{} }
}

function Save-Backup {
    $bak | ConvertTo-Json -Depth 6 | Set-Content $bakFile -Encoding UTF8
}

function Get-ActivePowerGuid {
    $out = powercfg /getactivescheme
    $m = [regex]::Match("$out", '[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}')
    if (-not $m.Success) { throw "Could not read active power scheme." }
    return $m.Value
}

# 3. Tweaks Catalog
$cv    = 'HKCU:\Software\Microsoft\Windows\CurrentVersion'
$ex    = "$cv\Explorer\Advanced"
$cdm   = "$cv\ContentDeliveryManager"
$pu    = 'HKCU:\Software\Policies\Microsoft\Windows'
$pm    = 'HKLM:\SOFTWARE\Policies\Microsoft\Windows'
$mouse = 'HKCU:\Control Panel\Mouse'
$tweaks = New-Object System.Collections.ArrayList

function Add-T($catAr, $catEn, $lvl, $nAr, $nEn, $dAr, $dEn, $spec) {
    $spec.C_Ar = $catAr
    $spec.C_En = $catEn
    $spec.L    = $lvl
    $spec.N_Ar = $nAr
    $spec.N_En = $nEn
    $spec.D_Ar = $dAr
    $spec.D_En = $dEn
    $spec.On   = $false
    [void]$tweaks.Add($spec)
}

# CPU & GPU
Add-T 'المعالج وكارت الشاشة' 'CPU & GPU' 2 'فعّل جدولة GPU العتادية (HAGS)' 'Enable Hardware GPU Scheduling' `
    'ينقل جدولة ذاكرة كارت الشاشة إلى الـ GPU لتقليل الكمون في الكروت المدعومة (يتطلب Restart).' `
    'Offloads GPU memory scheduling to supported GPUs to reduce latency (requires restart).' `
    @{R=@(,@('HKLM:\SYSTEM\CurrentControlSet\Control\GraphicsDrivers','HwSchMode',2))}

Add-T 'المعالج وكارت الشاشة' 'CPU & GPU' 1 'شغّل وضع الألعاب (Game Mode)' 'Enable Windows Game Mode' `
    'يمنح اللعبة النشطة أولوية أفضل في موارد المعالج وكارت الشاشة.' `
    'Prioritizes CPU and GPU resources for the active game.' `
    @{R=@(,@('HKCU:\Software\Microsoft\GameBar','AutoGameModeEnabled',1))}

Add-T 'المعالج وكارت الشاشة' 'CPU & GPU' 1 'اقفل تسجيل الألعاب في الخلفية (Game DVR)' 'Disable Background Game DVR' `
    'يوقف تسجيل الخلفية لتقليل استهلاك الرام وتذبذب الفريمات.' `
    'Turns off background game capture to save RAM and reduce frame spikes.' `
    @{R=@(@('HKCU:\System\GameConfigStore','GameDVR_Enabled',0), @("$cv\GameDVR",'AppCaptureEnabled',0))}

Add-T 'المعالج وكارت الشاشة' 'CPU & GPU' 2 'خطة طاقة الأداء العالي (High Performance)' 'High Performance Power Plan' `
    'يحوّل خطة الطاقة لأقصى أداء (قد يرفع الحرارة والبطارية على اللابتوب؛ قابل للتراجع).' `
    'Switches power plan to High Performance (higher heat/drain on laptops; reversible).' `
    @{P='HighPerf'}

Add-T 'المعالج وكارت الشاشة' 'CPU & GPU' 2 'ثبّت تفعيل أنوية المعالج (Unpark CPU Cores)' 'Unpark CPU Cores (100%)' `
    'يمنع إيقاف أنوية المعالج مؤقتاً أثناء الضغط (قابل للتراجع).' `
    'Prevents CPU core parking under load (reversible).' `
    @{P='UnparkCPU'}

Add-T 'المعالج وكارت الشاشة' 'CPU & GPU' 3 'عطّل Boost المعالج لتقليل الحرارة' 'Disable CPU Turbo Boost' `
    'يمنع رفع التردد فوق الأساسي لتقليل الحرارة (يقلل أقصى سرعة؛ قابل للتراجع).' `
    'Disables processor boost to lower temperatures (reduces peak speed; reversible).' `
    @{P='NoBoost'}

Add-T 'المعالج وكارت الشاشة' 'CPU & GPU' 3 'عطّل Multiplane Overlay (MPO)' 'Disable MPO' `
    'يعطّل MPO لحل مشاكل الشاشة السوداء أو الوميض في بعض الكروت (قابل للتراجع).' `
    'Disables MPO to fix black screens or flicker on some GPUs (reversible).' `
    @{R=@(,@('HKLM:\SOFTWARE\Microsoft\Windows\Dwm','OverlayTestMode',5))}

# Gaming & Network
Add-T 'الألعاب والشبكة' 'Gaming & Network' 2 'اقفل تسارع الماوس (1:1)' 'Disable Mouse Acceleration' `
    'يجعل حركة المؤشر 1:1 مع حركة يدك بدقة أعلى في التصويب.' `
    'Enforces 1:1 mouse movement without acceleration.' `
    @{R=@(@($mouse,'MouseSpeed','0'), @($mouse,'MouseThreshold1','0'), @($mouse,'MouseThreshold2','0'))}

Add-T 'الألعاب والشبكة' 'Gaming & Network' 2 'قلل تأخير حزم الشبكة (TcpNoDelay)' 'Reduce Network Packet Delay' `
    'يقلل تأخير إرسال الحزم الصغيرة لتحسين استجابة الألعاب الأونلاين (قابل للتراجع).' `
    'Reduces small packet batching delay for lower latency (reversible).' `
    @{NetTune=$true}

Add-T 'الألعاب والشبكة' 'Gaming & Network' 2 'عطّل IPv6 بالكامل' 'Disable IPv6' `
    'يعطّل بروتوكول IPv6 على محولات الشبكة (قابل للتراجع).' `
    'Disables IPv6 on network adapters (reversible).' `
    @{R=@(,@('HKLM:\SYSTEM\CurrentControlSet\Services\Tcpip6\Parameters','DisabledComponents',255))}

Add-T 'الألعاب والشبكة' 'Gaming & Network' 1 'فضّل IPv4 على IPv6' 'Prefer IPv4 over IPv6' `
    'يفضّل IPv4 مع الحفاظ على دعم IPv6 (قابل للتراجع).' `
    'Prefers IPv4 connections while keeping IPv6 support (reversible).' `
    @{R=@(,@('HKLM:\SYSTEM\CurrentControlSet\Services\Tcpip6\Parameters','DisabledComponents',32))}

Add-T 'الألعاب والشبكة' 'Gaming & Network' 2 'عطّل Teredo Tunneling' 'Disable Teredo' `
    'يعطّل واجهة Teredo إذا لم تكن بحاجة إليها.' `
    'Disables Teredo network tunneling interface.' `
    @{A={ netsh interface teredo set state disabled | Out-Null }}

Add-T 'الألعاب والشبكة' 'Gaming & Network' 1 'امسح كاش الـ DNS فوراً' 'Flush DNS Cache' `
    'يمسح ذاكرة أسماء المواقع المؤقتة لحل مشاكل الاتصال.' `
    'Clears DNS cache to resolve stale lookups.' `
    @{A={ ipconfig /flushdns | Out-Null }}

# Privacy & Ads
Add-T 'الخصوصية والإعلانات' 'Privacy & Ads' 1 'اقفل الإعلانات اللي بتتبعك' 'Disable Advertising ID' `
    'يمنع التطبيقات من استخدام رقمك الإعلاني للإعلانات الموجهة.' `
    'Prevents apps from using your advertising ID for targeted ads.' `
    @{R=@(,@("$cv\AdvertisingInfo",'Enabled',0))}

Add-T 'الخصوصية والإعلانات' 'Privacy & Ads' 1 'قلل بيانات التشخيص والـ Telemetry' 'Reduce Telemetry' `
    'يقلل بيانات التشخيص المرسلة ويعطّل DiagTrack و dmwappushservice.' `
    'Reduces telemetry and disables DiagTrack and dmwappushservice.' `
    @{R=@(,@("$pm\DataCollection",'AllowTelemetry',0)); S=@('DiagTrack','dmwappushservice')}

Add-T 'الخصوصية والإعلانات' 'Privacy & Ads' 1 'اقفل سجل النشاط والـ Timeline' 'Disable Activity History' `
    'يمنع ويندوز من تسجيل ومزامنة سجل الأنشطة.' `
    'Stops Windows from recording and syncing activity history.' `
    @{R=@(,@("$pm\System",'PublishUserActivities',0))}

Add-T 'الخصوصية والإعلانات' 'Privacy & Ads' 2 'اقفل تحديد الموقع الجغرافي' 'Disable Location Tracking' `
    'يمنع الوصول لموقعك الجغرافي (قد يؤثر على الطقس والخرائط).' `
    'Blocks access to location data (may affect Maps/Weather).' `
    @{R=@(,@("$pm\LocationAndSensors",'DisableLocation',1))}

Add-T 'الخصوصية والإعلانات' 'Privacy & Ads' 1 'اقفل التجارب المخصصة وإرسال الكتابة' 'Disable Tailored Tips & Typing' `
    'يمنع تخصيص الاقتراحات وإرسال بيانات الكتابة والـ Inking.' `
    'Disables tailored tips and typing/inking telemetry.' `
    @{R=@(@("$cv\Privacy",'TailoredExperiencesWithDiagnosticDataEnabled',0), @('HKCU:\Software\Microsoft\Input\TIPC','Enabled',0))}

Add-T 'الخصوصية والإعلانات' 'Privacy & Ads' 1 'شيل نتايج النت من قايمة Start' 'Disable Web Search in Start' `
    'يجعل بحث Start يعرض ملفاتك وبرامجك المحلية فقط.' `
    'Keeps Start search focused on local files and apps.' `
    @{R=@(@("$pu\Explorer",'DisableSearchBoxSuggestions',1), @('HKCU:\Software\Policies\Microsoft\Windows\Explorer','DisableSearchBoxSuggestions',1))}

Add-T 'الخصوصية والإعلانات' 'Privacy & Ads' 1 'اقفل البرامج المقترحة وإعلانات القفل' 'Block Suggested Apps & Lock Ads' `
    'يمنع التثبيت الصامت للبرامج المقترحة وإعلانات شاشة القفل.' `
    'Blocks silent app installs and lock screen ads.' `
    @{R=@(@($cdm,'SilentInstalledAppsEnabled',0), @($cdm,'SystemPaneSuggestionsEnabled',0), @($cdm,'SubscribedContent-338389Enabled',0), @($cdm,'RotatingLockScreenOverlayEnabled',0), @($cdm,'SubscribedContent-338387Enabled',0), @($ex,'ShowSyncProviderNotifications',0))}

Add-T 'الخصوصية والإعلانات' 'Privacy & Ads' 1 'عطّل ConsumerFeatures واقتراحات Store' 'Disable ConsumerFeatures & Store Search' `
    'يمنع تثبيت المحتوى الاستهلاكي واقتراحات بحث Microsoft Store.' `
    'Prevents consumer features and Store recommended search results.' `
    @{R=@(@("$pm\CloudContent",'DisableWindowsConsumerFeatures',1), @("$pm\Explorer",'DisableStoreSearchResults',1))}

# UI & Services
Add-T 'الشكل والخدمات' 'UI & Services' 1 'اقفل الـ Widgets وقلل الحركات والشفافية' 'Disable Widgets & Visual Clutter' `
    'يعطّل الـ Widgets ويقلل الحركات والشفافية ويسرّع القوائم.' `
    'Disables Widgets, reduces animations/transparency, and speeds up menus.' `
    @{R=@(@('HKLM:\SOFTWARE\Policies\Microsoft\Dsh','AllowNewsAndInterests',0), @('HKCU:\Control Panel\Desktop\WindowMetrics','MinAnimate','0'), @($ex,'TaskbarAnimations',0), @("$cv\Themes\Personalize",'EnableTransparency',0), @('HKCU:\Control Panel\Desktop','MenuShowDelay','50'), @("$cv\Explorer\Serialize",'StartupDelayInMSec',0))}

Add-T 'الشكل والخدمات' 'UI & Services' 1 'أظهر امتدادات الملفات وزر End Task' 'Show Extensions & End Task' `
    'يُظهر امتدادات الملفات ويفعّل زر End Task في شريط المهام.' `
    'Shows file extensions and enables taskbar End Task.' `
    @{R=@(@($ex,'HideFileExt',0), @("$ex\AdvancedTaskbarSettings",'TaskbarEndTask',1))}

Add-T 'الشكل والخدمات' 'UI & Services' 2 'قائمة كليك يمين الكلاسيكية (ويندوز 11)' 'Classic Context Menu' `
    'يرجّع قائمة كليك يمين الكلاسيكية في ويندوز 11 (يفضل Restart لـ Explorer).' `
    'Restores classic right-click menu in Windows 11.' `
    @{R=@(,@('HKCU:\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}\InprocServer32','(Default)',''))}

Add-T 'الشكل والخدمات' 'UI & Services' 2 'تأثيرات بصرية لأفضل أداء' 'Visual Effects - Best Performance' `
    'يضبط المؤثرات البصرية على أفضل أداء لتقليل استهلاك الذاكرة.' `
    'Sets visual effects to Best Performance for lower overhead.' `
    @{R=@(@('HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\VisualEffects','VisualFXSetting',2), @('HKCU:\Control Panel\Desktop','UserPreferencesMask',[byte[]](0x90,0x12,0x01,0x80,0x10,0x00,0x00,0x00)))}

Add-T 'الشكل والخدمات' 'UI & Services' 1 'عطّل خدمات نادرة وشارك التحديثات' 'Disable Rare Services & P2P' `
    'يعطّل Fax و MapsBroker و RetailDemo و RemoteRegistry ويمنع مشاركة التحديثات.' `
    'Disables Fax, MapsBroker, RetailDemo, RemoteRegistry and P2P updates.' `
    @{R=@(@("$pm\DeliveryOptimization",'DODownloadMode',0), @("$pm\WindowsUpdate\AU",'NoAutoRebootWithLoggedOnUsers',1)); S=@('MapsBroker','Fax','RetailDemo','RemoteRegistry')}

Add-T 'الشكل والخدمات' 'UI & Services' 3 'عطّل الطباعة أو البحث أو Xbox' 'Disable Spooler / Search / Xbox' `
    'خيارات متقدمة لإيقاف خدمات الطباعة أو الفهرسة أو Xbox.' `
    'Advanced toggles for Print Spooler, Search indexing, or Xbox services.' `
    @{S=@('Spooler','WSearch','XblAuthManager','XblGameSave','XboxNetApiSvc')}

Add-T 'الشكل والخدمات' 'UI & Services' 3 'عطّل Hibernation لتوفير المساحة' 'Disable Hibernation' `
    'يوقف ميزة السبات لتوفير مساحة ملف hiberfil.sys (قابل للتراجع).' `
    'Disables hibernation to free disk space (reversible).' `
    @{Hib=$true}

# Fixes & Cleanup
Add-T 'الإصلاحات والتنظيف' 'Fixes & Cleanup' 1 'إنشاء نقطة استعادة للنظام' 'Create Restore Point' `
    'ينشئ نقطة استعادة جديدة باسم MinaTweaks.' `
    'Creates a new restore point named MinaTweaks.' `
    @{A={
        Enable-ComputerRestore "$env:SystemDrive\"
        Checkpoint-Computer 'MinaTweaks' -RestorePointType MODIFY_SETTINGS | Out-Null
    }}

Add-T 'الإصلاحات والتنظيف' 'Fixes & Cleanup' 2 'إعادة ضبط إعدادات الشبكة' 'Network Reset' `
    'يعيد ضبط Winsock و TCP/IP و DNS لحل مشاكل الشبكة.' `
    'Resets Winsock, TCP/IP, and DNS.' `
    @{A={
        netsh winsock reset | Out-Null
        netsh int ip reset | Out-Null
        ipconfig /flushdns | Out-Null
    }}

Add-T 'الإصلاحات والتنظيف' 'Fixes & Cleanup' 2 'إعادة ضبط خدمات Windows Update' 'Reset Windows Update' `
    'يعيد ضبط خدمات التحديث لحل تعليق التحديثات.' `
    'Resets Windows Update services.' `
    @{A={
        Stop-Service wuauserv, bits, cryptsvc -Force -ErrorAction SilentlyContinue
        Start-Service cryptsvc, bits, wuauserv -ErrorAction SilentlyContinue
    }}

Add-T 'الإصلاحات والتنظيف' 'Fixes & Cleanup' 2 'امسح الملفات المؤقتة وكاش التحديثات' 'Clean Temp & Update Cache' `
    'يحذف ملفات Temp وملفات التحديثات القديمة لتفريغ المساحة.' `
    'Deletes temp files and old Windows Update cache.' `
    @{A={
        Get-ChildItem $env:TEMP, "$env:windir\Temp" -Force -ErrorAction SilentlyContinue | Remove-Item -Recurse -Force -ErrorAction SilentlyContinue
        Stop-Service wuauserv -Force -ErrorAction SilentlyContinue
        Remove-Item "$env:windir\SoftwareDistribution\Download\*" -Recurse -Force -ErrorAction SilentlyContinue
        Start-Service wuauserv -ErrorAction SilentlyContinue
    }}

Add-T 'الإصلاحات والتنظيف' 'Fixes & Cleanup' 3 'فرّغ سلة المهملات نهائياً' 'Empty Recycle Bin' `
    'يحذف كل ما في سلة المهملات نهائياً.' `
    'Permanently deletes items in Recycle Bin.' `
    @{A={ Clear-RecycleBin -Force -ErrorAction SilentlyContinue }}

# Remove Bloatware
$apps = [ordered]@{
    'Microsoft.BingNews'                     = @('الأخبار (News)', 'News')
    'Microsoft.BingWeather'                  = @('الطقس (Weather)', 'Weather')
    'Microsoft.GetHelp'                      = @('المساعدة (Get Help)', 'Get Help')
    'Microsoft.Getstarted'                   = @('النصائح (Tips)', 'Tips')
    'Microsoft.MicrosoftSolitaireCollection' = @('سوليتير (Solitaire)', 'Solitaire')
    'Microsoft.ZuneVideo'                    = @('الأفلام والتلفاز (Movies & TV)', 'Movies & TV')
    'Clipchamp.Clipchamp'                    = @('Clipchamp', 'Clipchamp')
    'Microsoft.Copilot'                      = @('Copilot', 'Copilot')
}
foreach ($pkg in $apps.Keys) {
    $arName, $enName = $apps[$pkg]
    Add-T 'إزالة البرامج' 'Remove Apps' 2 "احذف $arName" "Remove $enName" `
        "يزيل تطبيق $arName للمستخدم الحالي." `
        "Removes $enName for the current user." `
        @{X=$pkg}
}

# 4. Apply & Undo
$subProc = '54533251-82be-4824-96c1-47b60b740d00'
$minCore = '0cc5b647-c1df-4637-891a-dec35c318583'
$boost   = 'be337238-0d82-4146-a960-4f3749d470c7'

function Apply-Tweak($t) {
    foreach ($r in $t.R) {
        $p, $n, $v = $r
        $key = "reg|$p|$n"
        if (-not $bak.ContainsKey($key)) {
            $item = Get-Item $p -ErrorAction SilentlyContinue
            if ($item -and ($item.GetValueNames() -contains $n)) {
                $bak[$key] = @{E=$true; V=$item.GetValue($n); K="$($item.GetValueKind($n))"}
            } else { $bak[$key] = @{E=$false} }
            Save-Backup
        }
        if (-not (Test-Path $p)) { New-Item $p -Force | Out-Null }
        if ($v -is [byte[]]) {
            New-ItemProperty -Path $p -Name $n -Value $v -PropertyType Binary -Force | Out-Null
        } elseif ($v -is [string]) {
            New-ItemProperty -Path $p -Name $n -Value $v -PropertyType String -Force | Out-Null
        } else {
            New-ItemProperty -Path $p -Name $n -Value $v -PropertyType DWord -Force | Out-Null
        }
    }

    foreach ($s in $t.S) {
        $svc = Get-Service $s -ErrorAction SilentlyContinue
        if (-not $svc) { continue }
        if (-not $bak.ContainsKey("svc|$s")) {
            $bak["svc|$s"] = "$($svc.StartType)"
            Save-Backup
        }
        Stop-Service $s -Force -ErrorAction SilentlyContinue
        Set-Service $s -StartupType Disabled
    }

    if ($t.P -eq 'HighPerf') {
        if (-not $bak.ContainsKey('power_prev')) { $bak['power_prev'] = Get-ActivePowerGuid; Save-Backup }
        powercfg /setactive SCHEME_MIN
        if ($LASTEXITCODE) { throw 'High performance scheme unavailable.' }
    }

    if ($t.P -eq 'UnparkCPU') {
        $guid = Get-ActivePowerGuid
        if (-not $bak.ContainsKey("cpumin|$guid")) {
            $cur = powercfg /q $guid $subProc $minCore | Select-String 'Current AC Power Setting Index'
            $val = if ($cur) { [convert]::ToInt32(($cur.ToString().Split(':')[-1].Trim()), 16) } else { 0 }
            $bak["cpumin|$guid"] = $val; Save-Backup
        }
        powercfg /setacvalueindex $guid $subProc $minCore 100 | Out-Null
        powercfg /setactive $guid | Out-Null
    }

    if ($t.P -eq 'NoBoost') {
        $guid = Get-ActivePowerGuid
        if (-not $bak.ContainsKey("boost|$guid")) {
            $cur = powercfg /q $guid $subProc $boost | Select-String 'Current AC Power Setting Index'
            $val = if ($cur) { [convert]::ToInt32(($cur.ToString().Split(':')[-1].Trim()), 16) } else { 1 }
            $bak["boost|$guid"] = $val; Save-Backup
        }
        powercfg /setacvalueindex $guid $subProc $boost 0 | Out-Null
        powercfg /setactive $guid | Out-Null
    }

    if ($t.NetTune) {
        $ifPath = 'HKLM:\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters\Interfaces'
        Get-ChildItem $ifPath -ErrorAction SilentlyContinue | ForEach-Object {
            $p = $_.PSPath
            $key = "net|$($_.PSChildName)|TcpNoDelay"
            if (-not $bak.ContainsKey($key)) {
                $curVal = (Get-ItemProperty -Path $p -Name 'TcpNoDelay' -ErrorAction SilentlyContinue).TcpNoDelay
                $bak[$key] = @{E=($null -ne $curVal); V=$curVal}; Save-Backup
            }
            New-ItemProperty -Path $p -Name 'TcpNoDelay' -Value 1 -PropertyType DWord -Force | Out-Null
        }
    }

    if ($t.Hib) {
        if (-not $bak.ContainsKey('hib_prev')) {
            $hKey = 'HKLM:\SYSTEM\CurrentControlSet\Control\Power'
            $hVal = (Get-ItemProperty -Path $hKey -Name 'HibernateEnabled' -ErrorAction SilentlyContinue).HibernateEnabled
            $bak['hib_prev'] = if ($null -ne $hVal) { [int]$hVal } else { 1 }; Save-Backup
        }
        powercfg /hibernate off | Out-Null
    }

    if ($t.A) { & $t.A }
    if ($t.X) { Get-AppxPackage $t.X -ErrorAction SilentlyContinue | Remove-AppxPackage -ErrorAction SilentlyContinue }
}

function Undo-Tweak($t) {
    if ($t.A) { throw 'Cannot be undone here / لا يمكن التراجع من هنا.' }
    if ($t.X) { throw 'Reinstall from Microsoft Store / أعد التثبيت من Store.' }

    foreach ($r in $t.R) {
        $p, $n, $v = $r
        $key = "reg|$p|$n"
        if (-not $bak.ContainsKey($key)) { continue }
        $old = $bak[$key]
        if ($old.E) {
            $val = if ($old.K -eq 'Binary') { [byte[]]$old.V } elseif ($old.K -eq 'DWord') { [int]$old.V } else { $old.V }
            New-ItemProperty -Path $p -Name $n -Value $val -PropertyType $old.K -Force | Out-Null
        } else { Remove-ItemProperty -Path $p -Name $n -ErrorAction SilentlyContinue }
        $bak.Remove($key)
    }

    foreach ($s in $t.S) {
        $key = "svc|$s"
        if (-not $bak.ContainsKey($key)) { continue }
        $svc = Get-Service $s -ErrorAction SilentlyContinue
        if ($svc) {
            Set-Service $s -StartupType $bak[$key]
            if ($bak[$key] -eq 'Automatic') { Start-Service $s -ErrorAction SilentlyContinue }
        }
        $bak.Remove($key)
    }

    if ($t.P -eq 'HighPerf' -and $bak.ContainsKey('power_prev')) {
        powercfg /setactive $bak['power_prev'] | Out-Null; $bak.Remove('power_prev')
    }
    if ($t.P -eq 'UnparkCPU') {
        $guid = Get-ActivePowerGuid; $key = "cpumin|$guid"
        if ($bak.ContainsKey($key)) {
            powercfg /setacvalueindex $guid $subProc $minCore ([int]$bak[$key]) | Out-Null
            powercfg /setactive $guid | Out-Null; $bak.Remove($key)
        }
    }
    if ($t.P -eq 'NoBoost') {
        $guid = Get-ActivePowerGuid; $key = "boost|$guid"
        if ($bak.ContainsKey($key)) {
            powercfg /setacvalueindex $guid $subProc $boost ([int]$bak[$key]) | Out-Null
            powercfg /setactive $guid | Out-Null; $bak.Remove($key)
        }
    }
    if ($t.NetTune) {
        $ifPath = 'HKLM:\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters\Interfaces'
        Get-ChildItem $ifPath -ErrorAction SilentlyContinue | ForEach-Object {
            $p = $_.PSPath; $key = "net|$($_.PSChildName)|TcpNoDelay"
            if ($bak.ContainsKey($key)) {
                $old = $bak[$key]
                if ($old.E) { New-ItemProperty -Path $p -Name 'TcpNoDelay' -Value ([int]$old.V) -PropertyType DWord -Force | Out-Null }
                else { Remove-ItemProperty -Path $p -Name 'TcpNoDelay' -ErrorAction SilentlyContinue }
                $bak.Remove($key)
            }
        }
    }
    if ($t.Hib -and $bak.ContainsKey('hib_prev')) {
        if ([int]$bak['hib_prev'] -ne 0) { powercfg /hibernate on | Out-Null }
        $bak.Remove('hib_prev')
    }
    Save-Backup
}

# 5. WPF UI
[xml]$xaml = @"
<Window xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="Lord Mina Ehab Victor • FUTURE HUD" Width="1160" Height="740" MinWidth="900" MinHeight="580"
        WindowStartupLocation="CenterScreen" Background="#070B14" FontFamily="Segoe UI">
    <Window.Resources>
        <Style x:Key="HudBtn" TargetType="Button">
            <Setter Property="Background" Value="#0F172A"/>
            <Setter Property="Foreground" Value="#E2E8F0"/>
            <Setter Property="BorderBrush" Value="#1E293B"/>
            <Setter Property="BorderThickness" Value="1"/>
            <Setter Property="Padding" Value="10,8"/>
            <Setter Property="Margin" Value="0,0,0,7"/>
            <Setter Property="Cursor" Value="Hand"/>
        </Style>
        <Style x:Key="NeonBtn" TargetType="Button" BasedOn="{StaticResource HudBtn}">
            <Setter Property="Background" Value="#0891B2"/>
            <Setter Property="Foreground" Value="#FFFFFF"/>
            <Setter Property="BorderBrush" Value="#22D3EE"/>
            <Setter Property="FontWeight" Value="SemiBold"/>
        </Style>
        <Style x:Key="PillBtn" TargetType="Button">
            <Setter Property="Background" Value="#0F172A"/>
            <Setter Property="Foreground" Value="#94A3B8"/>
            <Setter Property="BorderBrush" Value="#1E293B"/>
            <Setter Property="BorderThickness" Value="1"/>
            <Setter Property="Padding" Value="12,5"/>
            <Setter Property="Margin" Value="0,0,8,0"/>
            <Setter Property="Cursor" Value="Hand"/>
        </Style>
    </Window.Resources>

    <Grid>
        <Grid.RowDefinitions>
            <RowDefinition Height="62"/>
            <RowDefinition Height="46"/>
            <RowDefinition Height="*"/>
            <RowDefinition Height="132"/>
        </Grid.RowDefinitions>

        <Border Grid.Row="0" Background="#0B1120" BorderBrush="#164E63" BorderThickness="0,0,0,1" Padding="18,0">
            <Grid>
                <Grid.ColumnDefinitions>
                    <ColumnDefinition Width="Auto"/>
                    <ColumnDefinition Width="*"/>
                    <ColumnDefinition Width="130"/>
                    <ColumnDefinition Width="300"/>
                </Grid.ColumnDefinitions>
                <StackPanel Grid.Column="0" Orientation="Horizontal" VerticalAlignment="Center">
                    <Border Background="#083344" BorderBrush="#22D3EE" BorderThickness="1" CornerRadius="6" Width="32" Height="32" Margin="0,0,10,0">
                        <TextBlock Text="◈" FontSize="17" Foreground="#22D3EE" HorizontalAlignment="Center" VerticalAlignment="Center"/>
                    </Border>
                    <TextBlock Text="Lord Mina Ehab Victor" FontSize="18" FontWeight="Bold" Foreground="#F8FAFC" VerticalAlignment="Center"/>
                    <Border Background="#1E1B4B" BorderBrush="#8B5CF6" BorderThickness="1" CornerRadius="10" Padding="8,2" Margin="10,0,0,0" VerticalAlignment="Center">
                        <TextBlock Text="FUTURE HUD" FontSize="10" Foreground="#C4B5FD" FontWeight="SemiBold"/>
                    </Border>
                </StackPanel>

                <Button Grid.Column="2" x:Name="BtnLang" Content="English / EN" Background="#0F172A" Foreground="#22D3EE"
                        BorderBrush="#0E7490" BorderThickness="1" Padding="8,4" Margin="0,0,12,0"
                        Height="32" VerticalAlignment="Center" Cursor="Hand" FontWeight="SemiBold"/>

                <Border Grid.Column="3" Background="#0F172A" BorderBrush="#1E293B" BorderThickness="1" CornerRadius="8" Height="34" VerticalAlignment="Center">
                    <Grid>
                        <TextBox x:Name="SearchBox" Background="Transparent" Foreground="#F8FAFC" BorderThickness="0" Padding="10,6" FontSize="13" VerticalContentAlignment="Center"/>
                        <TextBlock x:Name="SearchHint" Text="بحث / Search..." Foreground="#475569" IsHitTestVisible="False" VerticalAlignment="Center" Margin="12,0,0,0"/>
                    </Grid>
                </Border>
            </Grid>
        </Border>

        <Border Grid.Row="1" Background="#0A0F1C" BorderBrush="#1E293B" BorderThickness="0,0,0,1" Padding="18,0">
            <ScrollViewer HorizontalScrollBarVisibility="Auto" VerticalScrollBarVisibility="Disabled">
                <StackPanel x:Name="FilterPanel" Orientation="Horizontal" VerticalAlignment="Center"/>
            </ScrollViewer>
        </Border>

        <Grid Grid.Row="2">
            <Grid.ColumnDefinitions>
                <ColumnDefinition Width="245"/>
                <ColumnDefinition Width="*"/>
            </Grid.ColumnDefinitions>

            <Border Grid.Column="0" Background="#0B1120" BorderBrush="#1E293B" BorderThickness="0,0,1,0" Padding="14">
                <StackPanel>
                    <TextBlock Text="COMMAND" FontSize="10" FontWeight="Bold" Foreground="#22D3EE" Margin="0,0,0,8"/>
                    <Button x:Name="BtnApply" Content="نفّذ المحدد | Apply Selected" Style="{StaticResource NeonBtn}"/>
                    <Button x:Name="BtnUndo" Content="رجّع المحدد | Undo Selected" Style="{StaticResource HudBtn}"/>

                    <TextBlock Text="SELECTION" FontSize="10" FontWeight="Bold" Foreground="#A855F7" Margin="0,10,0,8"/>
                    <Button x:Name="BtnSelectAll" Content="اختيار الكل | Select All" Style="{StaticResource HudBtn}"/>
                    <Button x:Name="BtnSelectSafe" Content="اختيار الآمن | Select Safe" Style="{StaticResource HudBtn}"/>
                    <Button x:Name="BtnClear" Content="مسح الكل | Clear All" Style="{StaticResource HudBtn}"/>

                    <Border Background="#0F172A" BorderBrush="#0E7490" BorderThickness="1" CornerRadius="6" Padding="8" Margin="0,2,0,10">
                        <TextBlock x:Name="LblCount" Text="المحدد: 0" Foreground="#22D3EE" FontWeight="SemiBold" HorizontalAlignment="Center"/>
                    </Border>

                    <CheckBox x:Name="ChkRestore" Content="نقطة استعادة | Restore Point" IsChecked="True" Foreground="#CBD5E1" Margin="0,0,0,8"/>
                    <TextBlock Text="● أخضر / Green = آمن / Safe" FontSize="11" Foreground="#34D399" Margin="0,2,0,2"/>
                    <TextBlock Text="● أصفر / Yellow = فكّر الأول / Think First" FontSize="11" Foreground="#FBBF24" Margin="0,0,0,2"/>
                    <TextBlock Text="● أحمر / Red = خلي بالك / Careful" FontSize="11" Foreground="#FB7185"/>
                </StackPanel>
            </Border>

            <ScrollViewer Grid.Column="1" VerticalScrollBarVisibility="Auto" Padding="16">
                <WrapPanel x:Name="CardsPanel" Orientation="Horizontal"/>
            </ScrollViewer>
        </Grid>

        <Border Grid.Row="3" Background="#0B1120" BorderBrush="#164E63" BorderThickness="0,1,0,0" Padding="18,10">
            <Grid>
                <Grid.ColumnDefinitions>
                    <ColumnDefinition Width="*"/>
                    <ColumnDefinition Width="*"/>
                </Grid.ColumnDefinitions>
                <StackPanel Grid.Column="0" Margin="0,0,14,0">
                    <TextBlock Text="INTEL // DESCRIPTION" FontSize="10" FontWeight="Bold" Foreground="#22D3EE" Margin="0,0,0,4"/>
                    <TextBlock x:Name="DescText" Text="قف بالماوس أو اضغط على أي كارت لقراءة شرحه. Hover or click any card to read what it does." Foreground="#CBD5E1" TextWrapping="Wrap" FontSize="13"/>
                </StackPanel>
                <Grid Grid.Column="1">
                    <Grid.RowDefinitions>
                        <RowDefinition Height="Auto"/>
                        <RowDefinition Height="*"/>
                    </Grid.RowDefinitions>
                    <TextBlock Text="SYSTEM LOG" FontSize="10" FontWeight="Bold" Foreground="#A855F7" Margin="0,0,0,4"/>
                    <TextBox Grid.Row="1" x:Name="LogBox" Background="#060911" Foreground="#22D3EE" BorderBrush="#1E293B" BorderThickness="1" IsReadOnly="True" TextWrapping="Wrap" VerticalScrollBarVisibility="Auto" FontFamily="Consolas" FontSize="12" Padding="6"/>
                </Grid>
            </Grid>
        </Border>
    </Grid>
</Window>
"@

$reader = New-Object System.Xml.XmlNodeReader $xaml
$window = [Windows.Markup.XamlReader]::Load($reader)

$btnLang       = $window.FindName('BtnLang')
$searchBox     = $window.FindName('SearchBox')
$searchHint    = $window.FindName('SearchHint')
$filterPanel   = $window.FindName('FilterPanel')
$cardsPanel    = $window.FindName('CardsPanel')
$descText      = $window.FindName('DescText')
$logBox        = $window.FindName('LogBox')
$lblCount      = $window.FindName('LblCount')
$chkRestore    = $window.FindName('ChkRestore')
$btnApply      = $window.FindName('BtnApply')
$btnUndo       = $window.FindName('BtnUndo')
$btnSelectAll  = $window.FindName('BtnSelectAll')
$btnSelectSafe = $window.FindName('BtnSelectSafe')
$btnClear      = $window.FindName('BtnClear')

$bc = [Windows.Media.BrushConverter]::new()
$brCardIdle    = $bc.ConvertFromString('#0F172A')
$brCardHover   = $bc.ConvertFromString('#162238')
$brCardActive  = $bc.ConvertFromString('#082F49')
$brBdrIdle     = $bc.ConvertFromString('#1E293B')
$brBdrActive   = $bc.ConvertFromString('#22D3EE')
$brPillActive  = $bc.ConvertFromString('#0891B2')
$brPillIdle    = $bc.ConvertFromString('#0F172A')
$brPillTextAct = [Windows.Media.Brushes]::White
$brPillTextIdl = $bc.ConvertFromString('#94A3B8')
$brCatText     = $bc.ConvertFromString('#64748B')
$brLvl1        = $bc.ConvertFromString('#34D399')
$brLvl2        = $bc.ConvertFromString('#FBBF24')
$brLvl3        = $bc.ConvertFromString('#FB7185')

$lang = 'ar'
$currentCatKey = 'ALL'
$pillMap = @{}
$cardEntries = New-Object System.Collections.ArrayList

function Get-LevelBrush($lvl) {
    switch ($lvl) {
        1 { $brLvl1 }
        2 { $brLvl2 }
        3 { $brLvl3 }
        default { $brCatText }
    }
}

function Get-FlowDir {
    if ($lang -eq 'ar') { [Windows.FlowDirection]::RightToLeft } else { [Windows.FlowDirection]::LeftToRight }
}

function Get-CatName($t) { if ($lang -eq 'en') { $t.C_En } else { $t.C_Ar } }
function Get-TweakName($t) { if ($lang -eq 'en') { $t.N_En } else { $t.N_Ar } }
function Get-TweakDesc($t) { if ($lang -eq 'en') { $t.D_En } else { $t.D_Ar } }

function Log($m) {
    $logBox.AppendText("$m`r`n")
    $logBox.ScrollToEnd()
}

function Update-Count {
    $cnt = @($tweaks | Where-Object { $_.On }).Count
    $lblCount.Text = if ($lang -eq 'en') { "Selected: $cnt" } else { "المحدد: $cnt" }
}

function Apply-LangDirection {
    $fd = Get-FlowDir
    $cardsPanel.FlowDirection = $fd
    $descText.FlowDirection = $fd
    $searchBox.FlowDirection = $fd
    $searchHint.FlowDirection = $fd
}

function Refresh-CardVisual($entry) {
    $t = $entry.Tweak
    $entry.Grid.FlowDirection = (Get-FlowDir)
    $entry.CatLbl.Text = (Get-CatName $t)
    $entry.NameLbl.Text = (Get-TweakName $t)
    if ($t.On) {
        $entry.Card.Background = $brCardActive
        $entry.Card.BorderBrush = $brBdrActive
    } else {
        $entry.Card.Background = $brCardIdle
        $entry.Card.BorderBrush = $brBdrIdle
    }
}

function Refresh-Pills {
    foreach ($k in $pillMap.Keys) {
        $p = $pillMap[$k]
        $p.Btn.Content = $p.Label
        if ($k -eq $currentCatKey) {
            $p.Btn.Background = $brPillActive
            $p.Btn.Foreground = $brPillTextAct
        } else {
            $p.Btn.Background = $brPillIdle
            $p.Btn.Foreground = $brPillTextIdl
        }
    }
}

function Init-Pills {
    $filterPanel.Children.Clear()
    $pillMap.Clear()

    $allLabel = if ($lang -eq 'en') { 'All' } else { 'الكل' }
    $items = @([PSCustomObject]@{Key='ALL'; Label=$allLabel})
    $seen = @{}
    foreach ($t in $tweaks) {
        if (-not $seen.ContainsKey($t.C_En)) {
            $seen[$t.C_En] = $true
            $items += [PSCustomObject]@{Key=$t.C_En; Label=(Get-CatName $t)}
        }
    }

    foreach ($it in $items) {
        $btn = New-Object Windows.Controls.Button
        $btn.Content = $it.Label
        $btn.Style = $window.FindResource('PillBtn')
        $btn.Tag = $it.Key
        $btn.Add_Click({
            param($sender, $e)
            $script:currentCatKey = $sender.Tag
            Refresh-Pills
            Filter-Cards
        })
        [void]$filterPanel.Children.Add($btn)
        $pillMap[$it.Key] = @{Btn=$btn; Label=$it.Label}
    }
    Refresh-Pills
}

function Update-PillLabels {
    if ($pillMap.ContainsKey('ALL')) {
        $pillMap['ALL'].Label = if ($lang -eq 'en') { 'All' } else { 'الكل' }
    }
    foreach ($t in $tweaks) {
        if ($pillMap.ContainsKey($t.C_En)) {
            $pillMap[$t.C_En].Label = (Get-CatName $t)
        }
    }
    Refresh-Pills
}

function Init-Cards {
    $cardsPanel.Children.Clear()
    $cardEntries.Clear()

    foreach ($t in $tweaks) {
        $card = New-Object Windows.Controls.Border
        $card.Width = 285
        $card.MinHeight = 78
        $card.Margin = New-Object Windows.Thickness(0, 0, 12, 12)
        $card.CornerRadius = New-Object Windows.CornerRadius(8)
        $card.BorderThickness = New-Object Windows.Thickness(1)
        $card.Background = $brCardIdle
        $card.BorderBrush = $brBdrIdle
        $card.Cursor = [Windows.Input.Cursors]::Hand

        $grid = New-Object Windows.Controls.Grid
        $grid.Margin = New-Object Windows.Thickness(12, 9, 12, 9)

        $dot = New-Object Windows.Shapes.Ellipse
        $dot.Width = 8
        $dot.Height = 8
        $dot.HorizontalAlignment = 'Right'
        $dot.VerticalAlignment = 'Top'
        $dot.Margin = New-Object Windows.Thickness(0, 2, 0, 0)
        $dot.Fill = Get-LevelBrush $t.L

        $sp = New-Object Windows.Controls.StackPanel
        $sp.VerticalAlignment = 'Center'
        $sp.Margin = New-Object Windows.Thickness(0, 0, 14, 0)

        $catLbl = New-Object Windows.Controls.TextBlock
        $catLbl.Text = (Get-CatName $t)
        $catLbl.FontSize = 10
        $catLbl.Foreground = $brCatText
        $catLbl.FontWeight = 'SemiBold'

        $nameLbl = New-Object Windows.Controls.TextBlock
        $nameLbl.Text = (Get-TweakName $t)
        $nameLbl.FontSize = 12.5
        $nameLbl.FontWeight = 'SemiBold'
        $nameLbl.Foreground = [Windows.Media.Brushes]::White
        $nameLbl.TextWrapping = 'Wrap'
        $nameLbl.Margin = New-Object Windows.Thickness(0, 3, 0, 0)

        [void]$sp.Children.Add($catLbl)
        [void]$sp.Children.Add($nameLbl)
        [void]$grid.Children.Add($dot)
        [void]$grid.Children.Add($sp)
        $card.Child = $grid

        $hay = "$($t.N_Ar) $($t.N_En) $($t.D_Ar) $($t.D_En) $($t.C_Ar) $($t.C_En)".ToLower()
        $entry = [PSCustomObject]@{
            Tweak   = $t
            Card    = $card
            Grid    = $grid
            CatLbl  = $catLbl
            NameLbl = $nameLbl
            Hay     = $hay
        }
        $card.Tag = $entry
        [void]$cardEntries.Add($entry)

        $card.Add_MouseEnter({
            param($s, $e)
            $en = $s.Tag
            $descText.Text = "$(Get-TweakName $en.Tweak): $(Get-TweakDesc $en.Tweak)"
            if (-not $en.Tweak.On) { $s.Background = $brCardHover }
        })
        $card.Add_MouseLeave({
            param($s, $e)
            $en = $s.Tag
            if (-not $en.Tweak.On) { $s.Background = $brCardIdle }
        })
        $card.Add_MouseLeftButtonDown({
            param($s, $e)
            $en = $s.Tag
            $en.Tweak.On = -not $en.Tweak.On
            Refresh-CardVisual $en
            Update-Count
        })

        [void]$cardsPanel.Children.Add($card)
    }
}

function Filter-Cards {
    Apply-LangDirection
    $q = $searchBox.Text.Trim().ToLower()
    foreach ($en in $cardEntries) {
        $matchCat = ($currentCatKey -eq 'ALL') -or ($en.Tweak.C_En -eq $currentCatKey)
        $matchTxt = (-not $q) -or $en.Hay.Contains($q)
        $en.Card.Visibility = if ($matchCat -and $matchTxt) { [Windows.Visibility]::Visible } else { [Windows.Visibility]::Collapsed }
        Refresh-CardVisual $en
    }
}

$searchBox.Add_TextChanged({
    $searchHint.Visibility = if ($searchBox.Text.Length -gt 0) { [Windows.Visibility]::Hidden } else { [Windows.Visibility]::Visible }
    Filter-Cards
})

$btnLang.Add_Click({
    $lang = if ($lang -eq 'ar') { 'en' } else { 'ar' }
    $btnLang.Content = if ($lang -eq 'en') { 'العربية / AR' } else { 'English / EN' }
    Update-Count
    Update-PillLabels
    Filter-Cards
})

$btnSelectAll.Add_Click({
    foreach ($t in $tweaks) { $t.On = $true }
    Filter-Cards; Update-Count
    Log (if ($lang -eq 'en') { "Selected all ($($tweaks.Count))." } else { "تم اختيار الكل ($($tweaks.Count))." })
})

$btnSelectSafe.Add_Click({
    foreach ($t in $tweaks) { $t.On = ($t.L -eq 1 -and -not ($t.A -or $t.X)) }
    Filter-Cards; Update-Count
    $c = @($tweaks | Where-Object { $_.On }).Count
    Log (if ($lang -eq 'en') { "Selected safe reversible ($c)." } else { "تم اختيار الآمن القابل للتراجع ($c)." })
})

$btnClear.Add_Click({
    foreach ($t in $tweaks) { $t.On = $false }
    Filter-Cards; Update-Count
    Log (if ($lang -eq 'en') { "Selection cleared." } else { "تم مسح التحديد." })
})

function Invoke-Batch([bool]$apply) {
    $sel = @($tweaks | Where-Object { $_.On })
    if (-not $sel.Count) {
        Log (if ($lang -eq 'en') { "Nothing selected." } else { "لم يتم تحديد أي إعداد." })
        return
    }
    if ($apply) {
        $oneWay = @($sel | Where-Object { $_.A -or $_.X }).Count
        $msg = if ($lang -eq 'en') { "Apply $($sel.Count) selected item(s)?" } else { "سيتم تنفيذ $($sel.Count) إعداداً محدداً. نكمل؟" }
        if ($oneWay -gt 0) {
            $msg += if ($lang -eq 'en') { "`nWarning: $oneWay one-way item(s) cannot be undone here." } else { "`nتنبيه: يوجد $oneWay عنصر لا يمكن التراجع عنه من هنا." }
        }
        $title = if ($lang -eq 'en') { "Confirm" } else { "تأكيد التنفيذ" }
        if ([System.Windows.MessageBox]::Show($msg, $title, 'YesNo', 'Warning') -ne 'Yes') { return }

        if ($chkRestore.IsChecked) {
            try {
                Log (if ($lang -eq 'en') { "Creating restore point..." } else { "جاري إنشاء نقطة استعادة..." })
                Enable-ComputerRestore "$env:SystemDrive\"
                Checkpoint-Computer 'MinaTweaks' -RestorePointType MODIFY_SETTINGS -WarningVariable warn
                if ($warn) { Log "$warn" } else { Log (if ($lang -eq 'en') { "OK: Restore point created." } else { "تم إنشاء نقطة الاستعادة." }) }
            } catch {
                Log (if ($lang -eq 'en') { "Restore point failed; nothing applied: $_" } else { "فشل إنشاء نقطة الاستعادة ولم يتم تنفيذ شيء: $_" })
                return
            }
        }
    }
    foreach ($t in $sel) {
        $label = Get-TweakName $t
        try {
            if ($apply) { Apply-Tweak $t } else { Undo-Tweak $t }
            Log "OK   : $label"
        } catch {
            Log "FAIL : $label -> $_"
        }
    }
    Log (if ($lang -eq 'en') { "Done. Restart your PC to apply all changes cleanly." } else { "تم. يُنصح بعمل Restart للجهاز لتطبيق كل التغييرات بشكل كامل." })
}

$btnApply.Add_Click({ Invoke-Batch $true })
$btnUndo.Add_Click({ Invoke-Batch $false })

Init-Pills
Init-Cards
Filter-Cards
Update-Count
Log "FUTURE HUD READY // جاهز."
[void]$window.ShowDialog()
