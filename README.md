# Sanal Kütüphane (Virtual Library)

ASP.NET Core MVC ile geliştirilmiş bir online kitap satış ve kiralama uygulaması. Kullanıcılar kitapları kategorilere göre inceleyebilir, sepete ekleyip satın alabilir ya da kiralayabilir.

## Özellikler

- **Kullanıcı sistemi:** Kayıt olma, giriş ve profil sayfası
- **Katalog:** Kitapları listeleme, kategoriye göre filtreleme, kitap detay sayfası
- **Yönetim:** Kitap ekleme, düzenleme, silme ve kategori yönetimi
- **Sepet:** Sepete ekleme, çıkarma, sepet detayları
- **Sipariş:** Sepetten sipariş oluşturma ve geçmiş siparişleri görüntüleme
- **Kiralama:** Kitap kiralama ve kiralama detayları

## Mimari

Katmanlı bir yapı kullanıldı:

```
Controllers  →  Services  →  Repositories  →  AppDbContext (EF Core)  →  SQL Server
```

- **Repository Pattern:** Her varlık için repository, ortak işlemler için `GenericRepository<T>`
- **Service katmanı:** İş kuralları controller'dan ayrı tutuldu
- **Dependency Injection:** Tüm servis ve repository'ler `Program.cs` içinde kaydediliyor
- **Entity Framework Core (Code First):** `BaseEntities` üzerinden ortak alanlar

## Kullanılan Teknolojiler

- .NET 10, ASP.NET Core MVC
- Entity Framework Core + SQL Server
- Razor Views, CSS, JavaScript

## Çalıştırma

1. `KutuphaneSatis/appsettings.json` içindeki `DefaultConnection` bağlantı cümlesini kendi SQL Server'ına göre düzenle
2. Veritabanını oluştur:
   ```bash
   cd KutuphaneSatis
   dotnet ef database update
   ```
3. Uygulamayı başlat:
   ```bash
   dotnet run
   ```

## Lisans

MIT. Ayrıntılar için [LICENSE](LICENSE) dosyasına bak.

## Geliştirici

Batuhan Bektaş, Sakarya Üniversitesi Bilgisayar Mühendisliği
