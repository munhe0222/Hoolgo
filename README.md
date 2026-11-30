# ХоолГо – Дархан хотын хоол захиалгын апп (Flutter)

Бие даалтын ажил · Гүйцэтгэсэн: Г.Мөнх-Эрдэнэ (B242270124)

## VS Code дээр ажиллуулах

1. Zip-ийг задлаад `hoolgo` хавтсыг **VS Code → File → Open Folder**-оор нээнэ.
2. **Эхний удаа л** VS Code-ийн Terminal (Ctrl + `) дээр:
   ```
   flutter create --project-name hoolgo --org mn.hoolgo --platforms=android,web,windows .
   flutter pub get
   ```
   (эсвэл `ehluuleh.bat` файлыг давхар товшино)
   `flutter create .` нь зөвхөн дутуу android/web/windows хавтсуудыг үүсгэнэ, `lib/` кодыг өөрчлөхгүй.
3. Ажиллуулах:
   - Chrome дээр: `flutter run -d chrome`
   - Android утас/эмулятор дээр: төхөөрөмжөө сонгоод **F5** эсвэл `flutter run`

Туршилтын бүртгэл: **99112233 / 123456** (эсвэл шинээр бүртгүүлнэ)

## Хавтасны бүтэц

```
lib/
├── main.dart                     – апп эхлэх цэг
├── theme/app_theme.dart          – өнгө, загвар
├── models/                       – өгөгдлийн загварууд
│   ├── food.dart                 – хоол, ангилал
│   ├── restaurant.dart           – хоолны газар
│   ├── user.dart                 – хэрэглэгч
│   ├── cart_item.dart            – сагсны мөр
│   ├── order.dart                – захиалга, төлөв
│   └── delivery_address.dart     – хүргэх хаяг
├── data/
│   ├── foods.dart                – 80 хоол (4 ангилал × 20)
│   └── restaurants.dart          – 5 хоолны газар
├── state/app_state.dart          – аппын төлөв (ChangeNotifier)
├── services/
│   ├── location_service.dart     – GPS, хаяг олох, хүргэлтийн үнэ
│   └── image_service.dart        – хоолны бодит зураг (Wikipedia)
├── utils/format.dart             – ₮ формат, огноо
├── widgets/                      – дахин ашиглагддаг widget-ууд
│   ├── common.dart               – гарчиг, үнэлгээ, тоо ширхэг, хоосон дэлгэц
│   ├── food_card.dart            – хоолны карт, мөр
│   ├── food_image.dart           – хоолны зураг
│   └── restaurant_card.dart      – хоолны газрын карт
└── screens/                      – дэлгэц бүр тусдаа файл
    ├── splash_screen.dart        – 1. Эхлэл
    ├── login_screen.dart         – 2. Нэвтрэх
    ├── register_screen.dart      – 3. Бүртгүүлэх
    ├── main_screen.dart          – 4. Доод цэстэй үндсэн дэлгэц
    ├── home_screen.dart          – 5. Нүүр
    ├── restaurant_screen.dart    – 6. Хоолны газар
    ├── food_detail_screen.dart   – 7. Хоолны дэлгэрэнгүй, орц жор
    ├── search_screen.dart        – 8. Хайлт
    ├── favorites_screen.dart     – 9. Таалагдсан
    ├── cart_screen.dart          – 10. Сагс
    ├── checkout_screen.dart      – 11. Захиалга баталгаажуулах
    ├── address_screen.dart       – 12. Хүргэх хаяг (газрын зураг + GPS)
    ├── order_success_screen.dart – 13. Захиалга амжилттай
    ├── profile_screen.dart       – 14. Профайл
    ├── order_history_screen.dart – 15. Захиалгын түүх
    └── edit_profile_screen.dart  – 16. Мэдээлэл засах
```

## Ашигласан сангууд

| Сан | Үүрэг |
|---|---|
| geolocator | Утасны GPS байршил |
| flutter_map, latlong2 | Газрын зураг (Esri / OpenStreetMap) |
| http | Хаяг олох, хоолны зураг татах |

## Анхаарах

- Газрын зураг, хоолны зураг, хаяг интернэт шаардана. Интернэтгүй үед хоолны emoji гарна.
- Байршлын зөвшөөрлийг `android/app/src/main/AndroidManifest.xml`-д аль хэдийн нэмсэн.
- Хүргэлт зөвхөн Дархан-Уул аймгийн нутаг дэвсгэрт (хил нь ойролцоогоор).
- Өгөгдөл санах ойд хадгалагдана (апп хаахад бүртгэл, захиалга арилна).
