4.1 
Kullanici kodlari,projenin icindeki 'main.c' dosyasina yazilmalidir. CubeMX her "Generate Code" calistirdiginda kendi urettigi kodun uzerine yazar. Kodun silinmemesi icin mutlaka USER CODE BEGIN / USER CODE END bloklari arasina yazilmalidir.
4.2
.ioc dosyasi STM32 projenin donanim ayarlarini tutan yapilandirma dosyasidir. Pin ayarlari, saat(clock) hizlari ve haberlesme arayuzleri gibi islemler burada arayuz uzerinden yapilir.CubeMX araci ise bu dosyayi okur ve yapilan gorsel ayarlara bakarak mikrodenetleyiciyi baslatacak olan temel C kodlarini otomatik olarak uretir.
.ioc Dosyasinin Gorevleri:
1-Grafik arayuzde yapilan pin/cevre birimi ayarlarini depolar.
2-"Genrate code" basildiginda kodlari otomatik uretir.
3-GitHub'a yuklendiginde baskasi dosyayi acarak ayni yapilandirmayi aninda elde eder.
4-Cevre birimi cakismalarini gorsel olarak tespit eder.



 
