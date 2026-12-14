# Ders 1: İlk Program

## Program nedir?
Program, bilgisayara verdiğimiz **sırayla çalışan komutlar listesidir**. Bir yemek tarifi gibi düşün: adımlar yukarıdan aşağıya tek tek yapılır.

## İlk komutumuz
```csharp
Console.WriteLine("Merhaba Dünya!");
```
- `Console`: komut penceresi (siyah ekran)
- `WriteLine`: "bir satır yaz"
- `"Merhaba Dünya!"`: yazılacak metin. Metinler **çift tırnak** içinde olur.
- `;`: komutun bittiğini söyler. Unutursan program çalışmaz.

## Yorumlar
`//` ile başlayan satırlar yorumdur, bilgisayar onları görmezden gelir. Kendine not almak için kullan.

## Çalıştırma
```
dotnet run --project 01-ilk-program
```

## Alıştırmalar
1. `Program.cs` dosyasına kendi adını yazdıran bir satır ekle.
2. Alt alta 3 satırdan oluşan küçük bir şiir ya da en sevdiğin 3 yemeği yazdır.
3. Bilerek bir satırın sonundaki `;` işaretini sil ve çalıştır. Hata mesajı ne diyor? Sonra düzelt.
