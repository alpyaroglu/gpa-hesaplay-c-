# GPA Hedef 3.00

UAlbany (SUNY) değişim programı için 3.00 GPA hedefine ulaşmak üzere yaptığım hesaplayıcı.

## Ne yapar?
- Dokuz Eylül harf sistemiyle (AA=4.00, BA=3.50, BB=3.00, CB=2.50, CC=2.00, DC=1.50, DD=1.00, FD=0.50, FF=0.00) dönem ve genel GPA'yı hesaplar.
- Varsayılan puan aralıkları: AA 90–100, BA 85–89, BB 80–84, CB 75–79, CC 70–74, DC 65–69, DD 60–64, FD 50–59, FF 0–49.
- Ders ortalaması en yakın tam sayıya yuvarlanır (89,5 → 90 → AA).
- Her ders için vize, ödev, proje gibi kalemleri yüzdeleriyle girmeni sağlar.
- Hedef harf notu için finalden kaç alman gerektiğini gösterir.
- Puan → harf tablosu düzenlenebilir.
- Birden fazla kişi: Alp'in 2026-2027 Güz dersleri hazır gelir; "Yeni kişi" ile herkes boş bir hesapla kendi derslerini girebilir.
- Ortalama AKTS'ye ya da yerel krediye göre ağırlıklandırılabilir (varsayılan AKTS).

## Nasıl açılır?
`index.html` dosyasını tarayıcıda açman yeterli. Kurulum gerekmez.
Verilerin kendi tarayıcında saklanır (localStorage).

## Geliştirme
Claude Code ile adım adım geliştiriyorum. Yeni bir özellik için claude.ai/code'da bu depoyu seçip ne istediğini yazman yeterli.
