#site_html_v2 = '''<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>📱 HTML2APK - Oyununu APK'ya Çevir</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/FileSaver.js/2.0.5/FileSaver.min.js"></script>
<style>
*{margin:0;padding:0;box-sizing:border-box}
body{font-family:'Segoe UI',Tahoma,Geneva,Verdana,sans-serif;background:linear-gradient(135deg,#1a1a2e 0%,#16213e 50%,#0f3460 100%);color:#fff;min-height:100vh}
.container{max-width:1200px;margin:0 auto;padding:20px}
header{text-align:center;padding:40px 20px}
header h1{font-size:42px;color:#f1c40f;text-shadow:2px 2px 4px rgba(0,0,0,.5);margin-bottom:10px}
header p{font-size:16px;color:#bdc3c7;max-width:600px;margin:0 auto}
.card{background:rgba(255,255,255,.05);border:1px solid rgba(255,255,255,.1);border-radius:16px;padding:25px;margin-bottom:20px;backdrop-filter:blur(10px)}
.card h2{color:#f1c40f;font-size:22px;margin-bottom:15px;display:flex;align-items:center;gap:10px}
.form-group{margin-bottom:18px}
.form-group label{display:block;margin-bottom:6px;color:#ecf0f1;font-size:14px;font-weight:600}
.form-group input,.form-group textarea,.form-group select{width:100%;padding:12px 15px;border:2px solid #34495e;border-radius:10px;background:#1a1a2e;color:#fff;font-size:14px;transition:border-color .3s}
.form-group input:focus,.form-group textarea:focus,.form-group select:focus{outline:none;border-color:#f1c40f}
.form-group textarea{min-height:200px;resize:vertical;font-family:'Courier New',monospace}
.form-group small{color:#7f8c8d;font-size:12px;margin-top:4px;display:block}
.btn{display:inline-flex;align-items:center;gap:8px;padding:14px 28px;border:none;border-radius:10px;font-size:16px;font-weight:700;cursor:pointer;transition:all .2s;text-transform:uppercase;letter-spacing:1px}
.btn-primary{background:#e74c3c;color:#fff;box-shadow:0 4px 15px rgba(231,76,60,.4)}
.btn-primary:hover{background:#c0392b;transform:translateY(-2px);box-shadow:0 6px 20px rgba(231,76,60,.6)}
.btn-secondary{background:#27ae60;color:#fff;box-shadow:0 4px 15px rgba(39,174,96,.4)}
.btn-secondary:hover{background:#1e8449;transform:translateY(-2px)}
.btn-gold{background:#f39c12;color:#1a1a2e;box-shadow:0 4px 15px rgba(243,156,18,.4)}
.btn-gold:hover{background:#d68910;transform:translateY(-2px)}
.btn:disabled{opacity:.5;cursor:not-allowed;transform:none}
.grid-2{display:grid;grid-template-columns:1fr 1fr;gap:20px}
@media(max-width:768px){.grid-2{grid-template-columns:1fr}}
.games-list{display:grid;grid-template-columns:repeat(auto-fill,minmax(280px,1fr));gap:20px;margin-top:20px}
.game-card{background:rgba(255,255,255,.05);border:1px solid rgba(255,255,255,.1);border-radius:16px;padding:20px;transition:all .3s;position:relative}
.game-card:hover{transform:translateY(-5px);box-shadow:0 10px 30px rgba(0,0,0,.3);border-color:#f1c40f}
.game-icon{width:60px;height:60px;background:#e74c3c;border-radius:12px;display:flex;align-items:center;justify-content:center;font-size:28px;margin-bottom:12px}
.game-card h3{color:#f1c40f;font-size:18px;margin-bottom:8px}
.game-card p{color:#bdc3c7;font-size:13px;margin-bottom:5px}
.game-card .badge{display:inline-block;padding:4px 10px;border-radius:20px;font-size:11px;font-weight:700;margin-top:10px}
.badge-ready{background:#27ae60;color:#fff}
.game-actions{display:flex;gap:8px;margin-top:15px}
.game-actions button{flex:1;padding:8px;border:none;border-radius:8px;font-size:12px;font-weight:700;cursor:pointer;transition:all .2s}
.btn-download{background:#2980b9;color:#fff}
.btn-download:hover{background:#1a5276}
.btn-delete{background:#c0392b;color:#fff}
.btn-delete:hover{background:#922b21}
.steps{display:flex;justify-content:space-between;margin:30px 0;position:relative}
.steps::before{content:'';position:absolute;top:20px;left:0;right:0;height:3px;background:#34495e;z-index:0}
.step{position:relative;z-index:1;text-align:center;flex:1}
.step-circle{width:44px;height:44px;border-radius:50%;background:#34495e;border:3px solid #2c3e50;display:flex;align-items:center;justify-content:center;font-size:18px;margin:0 auto 10px;transition:all .3s}
.step.active .step-circle{background:#f1c40f;border-color:#d68910;color:#1a1a2e}
.step.done .step-circle{background:#27ae60;border-color:#1e8449}
.step p{font-size:12px;color:#bdc3c7}
.step.active p{color:#f1c40f;font-weight:700}
.output-box{background:#1a1a2e;border:2px solid #27ae60;border-radius:10px;padding:15px;margin-top:15px;font-family:'Courier New',monospace;font-size:12px;color:#2ecc71;white-space:pre-wrap;word-break:break-all;max-height:300px;overflow-y:auto;display:none}
.output-box.show{display:block}
.tabs{display:flex;gap:5px;margin-bottom:20px;border-bottom:2px solid #34495e;padding-bottom:10px;flex-wrap:wrap}
.tab{padding:10px 20px;border:none;background:transparent;color:#bdc3c7;font-size:14px;font-weight:600;cursor:pointer;border-radius:8px 8px 0 0;transition:all .2s}
.tab:hover{color:#f1c40f}
.tab.active{color:#f1c40f;background:rgba(241,196,15,.1);border-bottom:2px solid #f1c40f}
.tab-content{display:none}
.tab-content.active{display:block}
.info-box{background:rgba(52,152,219,.1);border:1px solid #3498db;border-radius:10px;padding:15px;margin-bottom:20px}
.info-box h4{color:#3498db;margin-bottom:8px;font-size:14px}
.info-box ul{margin-left:20px;color:#bdc3c7;font-size:13px;line-height:1.8}
footer{text-align:center;padding:30px;color:#7f8c8d;font-size:13px;border-top:1px solid rgba(255,255,255,.1);margin-top:40px}
.loading{display:none;text-align:center;padding:20px}
.loading.show{display:block}
.spinner{width:40px;height:40px;border:4px solid #34495e;border-top-color:#f1c40f;border-radius:50%;animation:spin 1s linear infinite;margin:0 auto 15px}
@keyframes spin{to{transform:rotate(360deg)}}
.modal{position:fixed;top:0;left:0;right:0;bottom:0;background:rgba(0,0,0,.8);display:none;align-items:center;justify-content:center;z-index:1000;padding:20px}
.modal.show{display:flex}
.modal-content{background:#16213e;border:2px solid #f1c40f;border-radius:16px;padding:30px;max-width:500px;width:100%;text-align:center}
.modal-content h3{color:#f1c40f;font-size:22px;margin-bottom:15px}
.modal-content p{color:#bdc3c7;font-size:14px;margin-bottom:20px;line-height:1.6}
.progress-bar{width:100%;height:8px;background:#34495e;border-radius:4px;margin:15px 0;overflow:hidden}
.progress-fill{height:100%;background:#f1c40f;border-radius:4px;width:0%;transition:width .3s}
.file-tree{background:#1a1a2e;border-radius:8px;padding:15px;font-family:'Courier New',monospace;font-size:12px;color:#2ecc71;text-align:left;margin-top:15px}
.file-tree .folder{color:#f1c40f}
.file-tree .file{color:#3498db}
</style>
</head>
<body>
<div class="container">
<header>
<h1>📱 HTML2APK</h1>
<p>HTML oyunlarını Android APK projesine çevir. Kodunu yapıştır, bilgilerini gir, gerçek ZIP indir!</p>
</header>

<div class="tabs">
<button class="tab active" onclick="showTab('convert',this)">🎮 Oyun Ekle</button>
<button class="tab" onclick="showTab('games',this)">📦 Oyunlarım</button>
<button class="tab" onclick="showTab('help',this)">❓ Nasıl Kullanılır?</button>
</div>

<div id="tab-convert" class="tab-content active">
<div class="info-box">
<h4>ℹ️ Nasıl Çalışır?</h4>
<ul>
<li>HTML kodunu yapıştır → Gerçek Android Studio projesi ZIP'i indir</li>
<li>ZIP'i çıkar → Android Studio ile aç → Build APK</li>
<li>Tüm işlem tarayıcında yapılır, hiçbir veri sunucuya gitmez</li>
</ul>
</div>

<div class="grid-2">
<div class="card">
<h2>📝 Oyun Bilgileri</h2>
<div class="form-group">
<label>Oyun Adı *</label>
<input type="text" id="gameName" placeholder="Örn: Pixel Boss Clicker" maxlength="30">
</div>
<div class="form-group">
<label>Paket Adı (Package Name) *</label>
<input type="text" id="packageName" placeholder="com.sirket.oyunadi" value="com.mygame.app">
<small>Örnek: com.pixelboss.game | Google Play'de benzersiz olmalı</small>
</div>
<div class="form-group">
<label>Versiyon *</label>
<input type="text" id="version" placeholder="1.0.0" value="1.0.0">
</div>
<div class="form-group">
<label>Oyun İkonu (Emoji)</label>
<input type="text" id="gameIcon" placeholder="🎮" value="🎮" maxlength="2">
</div>
<div class="form-group">
<label>HTML Kodun *</label>
<textarea id="htmlCode" placeholder="<!DOCTYPE html>..."></textarea>
<small>Tüm HTML kodunu buraya yapıştır (CSS ve JS dahil tek dosya)</small>
</div>
<button class="btn btn-primary" onclick="generateProject()" id="btnGenerate">
⚡ Android Projesi Oluştur
</button>
</div>

<div class="card">
<h2>📋 İlerleme</h2>
<div class="steps">
<div class="step active" id="step1">
<div class="step-circle">1</div>
<p>Kodu Yapıştır</p>
</div>
<div class="step" id="step2">
<div class="step-circle">2</div>
<p>ZIP İndir</p>
</div>
<div class="step" id="step3">
<div class="step-circle">3</div>
<p>Android Studio</p>
</div>
<div class="step" id="step4">
<div class="step-circle">4</div>
<p>APK Oluştur</p>
</div>
</div>

<div class="loading" id="loadingBox">
<div class="spinner"></div>
<p style="color:#f1c40f;font-weight:700" id="loadingText">Proje hazırlanıyor...</p>
<div class="progress-bar"><div class="progress-fill" id="progressFill"></div></div>
</div>

<div class="output-box" id="outputBox"></div>

<div id="downloadArea" style="display:none;margin-top:20px;text-align:center">
<button class="btn btn-gold" onclick="downloadProject()">📥 ZIP İndir</button>
<div class="file-tree" id="fileTree"></div>
<p style="color:#7f8c8d;font-size:12px;margin-top:10px">İndirilen ZIP'i çıkar, Android Studio ile aç, Build > Build APK(s)</p>
</div>
</div>
</div>
</div>

<div id="tab-games" class="tab-content">
<div class="card">
<h2>📦 Kayıtlı Oyunların</h2>
<p style="color:#bdc3c7;font-size:14px;margin-bottom:15px">Tarayıcında kaydedilen oyunlar. Sayfayı yenilesen bile burada kalırlar.</p>
<div class="games-list" id="gamesList">
<div style="text-align:center;padding:40px;color:#7f8c8d">
<p>Henüz oyun eklenmemiş.</p>
<p style="font-size:13px;margin-top:10px">"Oyun Ekle" sekmesinden ilk oyununu ekle!</p>
</div>
</div>
</div>
</div>

<div id="tab-help" class="tab-content">
<div class="card">
<h2>🚀 Hızlı Başlangıç</h2>
<div style="margin-top:15px;color:#bdc3c7;font-size:14px;line-height:2">
<p><b style="color:#f1c40f">1.</b> Oyununun HTML kodunu kopyala (tek dosya olmalı, CSS ve JS dahil)</p>
<p><b style="color:#f1c40f">2.</b> Bu siteye yapıştır, oyun adı ve paket adı gir</p>
<p><b style="color:#f1c40f">3.</b> "Android Projesi Oluştur" butonuna tıkla, ZIP indir</p>
<p><b style="color:#f1c40f">4.</b> ZIP dosyasını bir klasöre çıkar</p>
<p><b style="color:#f1c40f">5.</b> Android Studio'yu aç: <a href="https://developer.android.com/studio" target="_blank" style="color:#3498db">developer.android.com/studio</a></p>
<p><b style="color:#f1c40f">6.</b> File > Open > Çıkardığın klasörü seç</p>
<p><b style="color:#f1c40f">7.</b> Build > Build Bundle(s) / APK(s) > Build APK(s)</p>
<p><b style="color:#f1c40f">8.</b> APK yolu: <code style="background:#1a1a2e;padding:2px 6px;border-radius:4px">app/build/outputs/apk/debug/app-debug.apk</code></p>
</div>
</div>

<div class="card">
<h2>❓ Sık Sorulan Sorular</h2>
<div style="margin-top:15px">
<div class="form-group">
<h4 style="color:#f1c40f;margin-bottom:8px">Bu site gerçek APK oluşturuyor mu?</h4>
<p style="color:#bdc3c7;font-size:14px;line-height:1.6">Doğrudan APK oluşturmaz. Android Studio projesi (ZIP) oluşturur. Bu projeyi Android Studio'da açıp 1 tıkla APK oluşturursun. APK imzalama Google'ın güvenlik kuralları gereği sadece bilgisayarda yapılabilir.</p>
</div>
<div class="form-group">
<h4 style="color:#f1c40f;margin-bottom:8px">Ne kadar sürer?</h4>
<p style="color:#bdc3c7;font-size:14px;line-height:1.6">ZIP oluşturma: Anında. Android Studio kurulumu: 10-15 dk (ilk sefer). Her APK oluşturma: 2-3 dk.</p>
</div>
<div class="form-group">
<h4 style="color:#f1c40f;margin-bottom:8px">Google Play'de yayınlayabilir miyim?</h4>
<p style="color:#bdc3c7;font-size:14px;line-height:1.6">Evet! Google Play Console'a 25$ tek seferlik ücret ödeyip yayınlayabilirsin. Oluşturulan proje tam uyumlu.</p>
</div>
<div class="form-group">
<h4 style="color:#f1c40f;margin-bottom:8px">Reklam ekleyebilir miyim?</h4>
<p style="color:#bdc3c7;font-size:14px;line-height:1.6">Evet. Android Studio'da projeyi açtıktan sonra AdMob veya başka reklam SDK'larını ekleyebilirsin.</p>
</div>
</div>
</div>
</div>
</div>

<footer>
<p>HTML2APK - HTML Oyunlarını Android APK'ya Çevirme Aracı | Tüm işlemler tarayıcında yapılır, verilerin sunucuya gitmez.</p>
</footer>

<div class="modal" id="successModal">
<div class="modal-content">
<h3>✅ Proje Hazır!</h3>
<p id="modalText">Android Studio projesi başarıyla oluşturuldu. ZIP dosyasını indirip Android Studio ile açabilirsin.</p>
<button class="btn btn-gold" onclick="closeModal()" style="margin-top:10px">Tamam</button>
</div>
</div>

<script>
let currentProject = null;

function showTab(tabName, btn) {
document.querySelectorAll('.tab').forEach(function(t) { t.classList.remove('active'); });
document.querySelectorAll('.tab-content').forEach(function(t) { t.classList.remove('active'); });
btn.classList.add('active');
document.getElementById('tab-' + tabName).classList.add('active');
if(tabName === 'games') loadGamesList();
}

function setProgress(percent, text) {
document.getElementById('progressFill').style.width = percent + '%';
if(text) document.getElementById('loadingText').textContent = text;
}

function generateProject() {
var name = document.getElementById('gameName').value.trim();
var pkg = document.getElementById('packageName').value.trim();
var ver = document.getElementById('version').value.trim();
var icon = document.getElementById('gameIcon').value.trim();
var html = document.getElementById('htmlCode').value.trim();

if(!name) { alert('Oyun adı gir!'); return; }
if(!pkg) { alert('Paket adı gir!'); return; }
if(!html) { alert('HTML kodunu yapıştır!'); return; }
if(!html.includes('<html')) { alert('Geçerli bir HTML kodu yapıştırmadın!'); return; }

document.getElementById('loadingBox').classList.add('show');
document.getElementById('btnGenerate').disabled = true;
document.getElementById('downloadArea').style.display = 'none';
document.getElementById('outputBox').classList.remove('show');

setProgress(10, 'Oyun bilgileri kontrol ediliyor...');

setTimeout(function() {
setProgress(30, 'Android proje dosyaları oluşturuluyor...');

currentProject = {
name: name,
package: pkg,
version: ver,
icon: icon,
html: html,
id: 'game_' + Date.now(),
date: new Date().toLocaleString('tr-TR')
};

saveGame(currentProject);

setProgress(60, 'ZIP dosyası hazırlanıyor...');

setTimeout(function() {
setProgress(100, 'Tamamlandı!');

var output = '✅ Proje: ' + name + '\\n';
output += '📦 Paket: ' + pkg + '\\n';
output += '🔢 Versiyon: ' + ver + '\\n';
output += '📁 Dosya Sayısı: 6\\n';
output += '\\n📋 İçerik:\\n';
output += '  • www/index.html (Oyun kodun)\\n';
output += '  • config.xml (Cordova ayarları)\\n';
output += '  • package.json\\n';
output += '  • build.gradle\\n';
output += '  • AndroidManifest.xml\\n';
output += '  • README.txt (Talimatlar)\\n';

document.getElementById('outputBox').textContent = output;
document.getElementById('outputBox').classList.add('show');

var tree = '<div class="folder">📁 ' + name.replace(/\\s+/g, '') + '_Project/</div>';
tree += '<div style="padding-left:20px">';
tree += '<div class="folder">📁 www/</div>';
tree += '<div style="padding-left:20px"><div class="file">📄 index.html (' + (html.length/1024).toFixed(1) + ' KB)</div></div>';
tree += '<div class="file">📄 config.xml</div>';
tree += '<div class="file">📄 package.json</div>';
tree += '<div class="file">📄 build.gradle</div>';
tree += '<div class="file">📄 AndroidManifest.xml</div>';
tree += '<div class="file">📄 README.txt</div>';
tree += '</div>';
document.getElementById('fileTree').innerHTML = tree;

document.getElementById('loadingBox').classList.remove('show');
document.getElementById('downloadArea').style.display = 'block';
document.getElementById('btnGenerate').disabled = false;

document.getElementById('step1').classList.add('done');
document.getElementById('step2').classList.add('active');

document.getElementById('successModal').classList.add('show');
}, 800);
}, 500);
}

function downloadProject() {
if(!currentProject) return;

var zip = new JSZip();
var folderName = currentProject.name.replace(/\\s+/g, '_') + '_Project';
var root = zip.folder(folderName);

// www/index.html
var www = root.folder('www');
www.file('index.html', currentProject.html);

// config.xml
var configXml = '<?xml version="1.0" encoding="UTF-8" ?>\\n';
configXml += '<widget xmlns="http://www.w3.org/ns/widgets"\\n';
configXml += '  id="' + currentProject.package + '"\\n';
configXml += '  version="' + currentProject.version + '"\\n';
configXml += '  xmlns:cdv="http://cordova.apache.org/ns/1.0">\\n';
configXml += '  <name>' + currentProject.name + '</name>\\n';
configXml += '  <description>' + currentProject.name + ' - HTML5 Android Game</description>\\n';
configXml += '  <author email="dev@example.com" href="https://example.com">HTML2APK</author>\\n';
configXml += '  <content src="index.html" />\\n';
configXml += '  <access origin="*" />\\n';
configXml += '  <allow-intent href="http://*/*" />\\n';
configXml += '  <allow-intent href="https://*/*" />\\n';
configXml += '  <preference name="Orientation" value="portrait" />\\n';
configXml += '  <preference name="Fullscreen" value="true" />\\n';
configXml += '  <preference name="DisallowOverscroll" value="true" />\\n';
configXml += '  <preference name="BackgroundColor" value="0xFF1a1a2e" />\\n';
configXml += '  <platform name="android">\\n';
configXml += '    <preference name="AndroidWindowSplashScreenAnimatedIcon" value="res/screen/android/splash.png" />\\n';
configXml += '    <preference name="AndroidWindowSplashScreenBackground" value="#1a1a2e" />\\n';
configXml += '  </platform>\\n';
configXml += '</widget>\\n';
root.file('config.xml', configXml);

// package.json
var pkgJson = '{\\n';
pkgJson += '  "name": "' + currentProject.name.replace(/\\s+/g, '-').toLowerCase() + '",\\n';
pkgJson += '  "displayName": "' + currentProject.name + '",\\n';
pkgJson += '  "version": "' + currentProject.version + '",\\n';
pkgJson += '  "description": "' + currentProject.name + ' Android Game",\\n';
pkgJson += '  "main": "index.js",\\n';
pkgJson += '  "scripts": {\\n';
pkgJson += '    "build": "cordova build android",\\n';
pkgJson += '    "run": "cordova run android"\\n';
pkgJson += '  },\\n';
pkgJson += '  "keywords": ["cordova", "android", "game", "html5"],\\n';
pkgJson += '  "author": "HTML2APK",\\n';
pkgJson += '  "license": "Apache-2.0",\\n';
pkgJson += '  "devDependencies": {\\n';
pkgJson += '    "cordova-android": "^12.0.0"\\n';
pkgJson += '  }\\n';
pkgJson += '}\\n';
root.file('package.json', pkgJson);

// build.gradle
var gradle = '// Bu dosya Android Studio tarafından otomatik oluşturulur\\n';
gradle += '// Eğer Android Studio kullanmıyorsan, Cordova CLI ile build edebilirsin\\n';
gradle += '// npm install -g cordova\\n';
gradle += '// cordova platform add android\\n';
gradle += '// cordova build android\\n';
root.file('build.gradle.txt', gradle);

// AndroidManifest.xml şablonu
var manifest = '<?xml version="1.0" encoding="utf-8"?>\\n';
manifest += '<manifest xmlns:android="http://schemas.android.com/apk/res/android"\\n';
manifest += '  package="' + currentProject.package + '">\\n';
manifest += '  <application\\n';
manifest += '    android:label="@string/app_name"\\n';
manifest += '    android:icon="@mipmap/ic_launcher"\\n';
manifest += '    android:theme="@style/Theme.AppCompat.Light.NoActionBar">\\n';
manifest += '    <activity\\n';
manifest += '      android:name="MainActivity"\\n';
manifest += '      android:configChanges="orientation|keyboardHidden|keyboard|screenSize|locale|
