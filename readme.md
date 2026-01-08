# CurrencyTracker Projesi

Bu proje, Görsel Programlama dersi final ödevi için hazırlanmış bir Konsol Uygulamasıdır.

## Projenin Amacı
Frankfurter API servisini kullanarak anlık döviz kurlarını çekmek, bu verileri hafızada tutarak kullanıcıya listeleme, arama ve sıralama gibi işlemleri LINQ sorguları kullanarak sunmaktır.

## Kullanılan Teknolojiler
- C# .NET Console Application
- HttpClient (API bağlantısı için)
- Newtonsoft.Json / System.Text.Json (JSON verisini çözümlemek için)
- LINQ (Veri sorgulama işlemleri için)
- Asenkron Programlama (async/await)

## Nasıl Çalışır?
1. Uygulama açıldığında `https://api.frankfurter.app/latest?from=TRY` adresine istek atar.
2. Gelen JSON verisi `CurrencyResponse` sınıfına deserialize edilir.
3. `Rates` dictionary yapısı LINQ `Select` metodu ile `List<Currency>` listesine çevrilir.
4. Kullanıcı menüden seçim yaparak bu liste üzerinde işlem yapar.

## Kullanılan LINQ Metotları
- **Select:** Dictionary yapısındaki veriyi Currency listesine çevirmek için kullanıldı.
- **Where:** Döviz kodu arama ve belirli değerden büyük kurları filtrelemek için kullanıldı.
- **OrderBy / OrderByDescending:** Kurları değere göre sıralamak için kullanıldı.
- **Count, Max, Min, Average:** İstatistiksel verileri hesaplamak için kullanıldı.

