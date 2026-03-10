# PHP Sanal POS Entegrasyon Sınıfları

Garanti BBVA ve İş Bankası (Asseco/Nestpay) için PHP sanal POS entegrasyon sınıfları. Her iki sınıf da dış bağımlılıktan arındırılmış olup tek dosyayla çalışır.

| Dosya | Banka | Sınıf Adı |
| --- | --- | --- |
| `class.garantipos.php` | Garanti BBVA | `GarantiPos` |
| `class.asseco.isbank.pos.php` | İş Bankası (Asseco/Nestpay) | `isbankPOS` |

---

# Garanti BBVA Sanal POS — `GarantiPos`

Garanti BBVA GVPS altyapısı ile 3D Secure (3PAY) destekli PHP entegrasyon sınıfı.

## Özellikler

- **3D Secure Desteği**: Yönlendirme için gerekli gizli form alanlarını oluşturur.
- **Bağımsız**: Dış fonksiyon veya kütüphane gerektirmez.
- **Hash Algoritması**: `SHA1` (Garanti GVPS standardı).
- **Loglama**: Tüm iletişim `garanti_pos.log` dosyasına yazılır.
- **Desteklenen İşlemler**: Satış (3D), PostAuth, İptal, İade, Sipariş Sorgulama.

## Kurulum

```php
require_once 'class.garantipos.php';
```

## Yapılandırma

```php
$pos = new GarantiPos('https://siteniz.com', 'TEST'); // Canlı için 'PROD'

$pos->parametre = [
    'strTerminalID'        => 'terminal_id_niz',
    'strTerminalMerchantID'=> 'uye_isyeri_numaraniz',
    'strStoreKey'          => '3d_secure_anahtariniz',
    'strProvisionPassword' => 'provizyon_sifreniz',
    'strTerminalUserID'    => 'terminal_kullanici_adiniz',
    'strSuccessURL'        => '/odeme/basarili.php',
    'strErrorURL'          => '/odeme/hata.php',
];
```

> **TEST modu:** `TEST` geçildiğinde sınıf otomatik olarak Garanti'nin test ortam URL'lerini ve test bilgilerini kullanır. Herhangi bir ek ayar gerekmez.

## Temel Kullanım

### 1. 3D Secure Ödeme Başlatma

```php
$pos->parametre['strOrderID'] = 'SIPARIS-' . time();
$pos->parametre['strAmount']  = 100.50 * 100; // Kuruş cinsinden (10050)
$pos->parametre['taksit']     = 0;            // Tek çekim için 0 veya boş

$pos->parametre_duzenle(); // Parametreleri uygula ve hash hesapla

echo '<form action="' . $pos->sanal_pos_url . '" method="POST">';
echo $pos->form_input_hidden();
echo '<input type="submit" value="Şimdi Öde">';
echo '</form>';
```

### 2. Callback — Bankadan Dönüş

Bankanın yönlendirdiği `basarili.php` veya `hata.php` sayfanızda:

```php
$pos = new GarantiPos('https://siteniz.com', 'PROD');
$pos->parametre = [ /* ... bilgiler ... */ ];
$pos->callback();

if ($pos->odeme_yapildi()) {
    echo "Ödeme başarılı! Hata Kodu: " . $pos->strReasonCodeValue;
    // Siparişi tamamla
} else {
    echo "Ödeme başarısız: " . $pos->aciklama;
}
```

### 3. İptal

Gün sonu yapılmamış işlemler için:

```php
$result = $pos->iptal_yap('SIPARIS_ID');

if ($result['status'] === 'success') {
    echo "İptal başarılı!";
} else {
    echo "Hata: " . $result['message'];
}
```

### 4. İade

```php
$result = $pos->iade_yap('SIPARIS_ID', 50.00); // 50.00 TL iade

if ($result['status'] === 'success') {
    echo "İade başarılı!";
}
```

### 5. Sipariş Sorgulama

```php
$info = $pos->order_sorgula('SIPARIS_ID');

// $info['status']  -> 'success' | 'error'
// $info['code']    -> Banka hata kodu
// $info['raw_response'] -> Ham XML yanıtı
print_r($info);
```

## Metot Özeti

| Metot | Açıklama |
| --- | --- |
| `parametre_duzenle()` | Parametreleri uygular, hash hesaplar. |
| `form_input_hidden()` | 3D Secure formu için HTML hidden alanlarını döndürür. |
| `callback()` | Bankadan dönen POST'u işler. |
| `odeme_yapildi()` | Ödeme başarılıysa `true` döner. |
| `iptal_yap($orderId)` | İptal (Void) işlemi. |
| `iade_yap($orderId, $amount)` | İade (Refund) işlemi. |
| `postauth_yap($orderId, $amount)` | Ön provizyon kapama. |
| `order_sorgula($orderId)` | Sipariş/işlem durumu sorgular. |
| `banka_donus_kod_yazi($code, $lang)` | Hata kodunu metne çevirir (`tr` / `en`). |

## Gereksinimler

- PHP 7.2+
- `php-curl` eklentisi aktif olmalı
- Log dosyası için sınıf dizini yazılabilir (`writable`) olmalı

---

# İş Bankası Sanal POS (Nestpay) — `isbankPOS`

İş Bankası Sanal POS (Asseco/Nestpay altyapısı) ile 3D Secure (3D Pay) destekli PHP entegrasyon sınıfı.

## Özellikler

- **3D Secure Desteği**: Kart bilgileri alındıktan sonra `gecis_form_olustur_yaz()` ile bankaya güvenli POST yapılır.
- **Bağımsız**: Dış fonksiyon veya kütüphane gerektirmez.
- **Hash Algoritması**: `SHA512` — bankadan dönen `HASH` alanı her zaman doğrulanır.
- **Loglama**: Tüm iletişim `isbank_pos.log` dosyasına yazılır.
- **Desteklenen İşlemler**: Satış (Auth), PostAuth, İptal, İade, Sipariş Sorgulama.

## Kurulum

```php
require_once 'class.asseco.isbank.pos.php';
```

## Yapılandırma

```php
$pos = new isbankPOS('https://siteniz.com', 'TEST'); // Canlı için 'PROD'

$pos->parametre = [
    'clientid'     => 'musteri_no_veya_terminal_id', // Örn: 700669830929
    'storekey'     => '3d_secure_store_key',
    'api_username' => 'api_kullanici_adiniz',        // İptal/İade API işlemleri için
    'api_password' => 'api_sifreniz',
    'okUrl'        => '/odeme/basarili.php',
    'failUrl'      => '/odeme/hata.php',
];

$pos->parametre_duzenle();
```

> **TEST modu:** `TEST` geçildiğinde test ortamı URL'leri, test `clientid` ve `storekey` değerleri sınıf tarafından otomatik set edilir.

## Temel Kullanım

### 1. 3D Secure Ödeme Başlatma

İş Bankası'nda kart bilgileri önce kendi formunuzda toplanır, ardından `gecis_form_olustur_yaz()` ile bankaya aktarılır:

```php
// Kart ve sipariş bilgilerini $_POST'a yazın
$_POST['oid']    = 'SIPARIS-' . time();
$_POST['amount'] = '150.00'; // Ondalıklı TL (kuruş değil)
$_POST['pan']    = '1234567812345678';
$_POST['Ecom_Payment_Card_ExpDate_Month'] = '12';
$_POST['Ecom_Payment_Card_ExpDate_Year']  = '25';
$_POST['cv2']     = '123';
$_POST['okUrl']   = 'https://siteniz.com/cc_basarili.php';
$_POST['failUrl'] = 'https://siteniz.com/cc_hata.php';

// SHA512 hash hesaplar, formu oluşturur ve JS ile otomatik POST eder
echo $pos->gecis_form_olustur_yaz($pos->banka_sp_url, $pos->storekey);
```

### 2. Callback — Bankadan Dönüş

Bankanın yönlendirdiği `okUrl` veya `failUrl` sayfanızda:

```php
$pos = new isbankPOS('https://siteniz.com', 'PROD');
$pos->parametre = [ /* ... bilgiler ... */ ];
$pos->parametre_duzenle();
$pos->callback(); // Hash doğrular ve ödeme durumunu belirler

if ($pos->odeme_yapildi()) {
    echo "Ödeme başarılı!";
    // Siparişi tamamla
} else {
    echo "Ödeme başarısız: " . $pos->ErrMsg;
}
```

### 3. İptal

Gün sonu yapılmamış işlemler için (API üzerinden):

```php
$result = $pos->iptal_yap('SIPARIS_ID');

if ($result['status'] === 'success') {
    echo "İptal başarılı!";
} else {
    echo "Hata: " . $result['message'];
}
```

### 4. İade

```php
$result = $pos->iade_yap('SIPARIS_ID', 50.00); // 50.00 TL iade

if ($result['status'] === 'success') {
    echo "İade başarılı!";
}
```

### 5. PostAuth — Ön Provizyon Kapama

Daha önce `PreAuth` ile alınan ön provizyonu gerçek satışa çevirmek için:

```php
$result = $pos->postauth_yap('SIPARIS_ID', 150.00);

if ($result['status'] === 'success') {
    echo "PostAuth başarılı! AuthCode: " . $result['authCode'];
}
```

### 6. Sipariş Sorgulama

```php
$sorgu = $pos->order_sorgula('SIPARIS_ID');

// $sorgu['status']            -> 'success' | 'failed'
// $sorgu['transactionStatus'] -> 'S': Başarılı, 'V': İptal, 'A': Ön Provizyon
// $sorgu['amount']            -> TL cinsinden tutar
// $sorgu['authCode']          -> Banka onay kodu
print_r($sorgu);
```

## Metot Özeti

| Metot | Açıklama |
| --- | --- |
| `parametre_duzenle()` | Parametreleri sınıfa uygular, URL'leri tamamlar. |
| `gecis_form_olustur_yaz($url, $key)` | `$_POST`'tan SHA512 hashli 3D formu oluşturur. |
| `verifyHash($postData)` | Bankadan dönen HASH'i doğrular. |
| `callback()` | Banka dönüşünü işler, hash kontrolü yapar. |
| `odeme_yapildi()` | Ödeme başarılıysa `true` döner. |
| `iptal_yap($orderId)` | İptal (Void) işlemi. |
| `iade_yap($orderId, $amount)` | İade (Refund) işlemi. |
| `postauth_yap($orderId, $amount)` | Ön provizyon kapama (PostAuth). |
| `order_sorgula($orderId)` | Sipariş/işlem durumu sorgular. |
| `md_status_mesaj($id)` | 3D Secure MD durum kodunu açıklar. |

## Gereksinimler

- PHP 7.2+
- `php-curl` eklentisi aktif olmalı
- Log dosyası için sınıf dizini yazılabilir (`writable`) olmalı

---

## Lisans

Bu proje açık kaynaklıdır. Kendi entegrasyonlarınız için özgürce kullanabilir ve değiştirebilirsiniz.
