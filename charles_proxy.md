### Map Local — подмена картинки товара

**Цель:** Заменить картинку товара.

**Процесс:**
1. Сохранить любое локальное изображение как `new_image.jpg`.
2. Найти запрос к картинке товара.
3. `Tools` → `Map Local` → Add:
   - Protocol: `https`  
   - Host: `rst-basket-cdn-08.geobasket.ru`
   - Port: `443`
   - Path: `/vol2769/part276911/276911912/images/big/1.webp`
   - Query: не указано
   - Local path: локальный путь к сохраненному изображению.
   - `Done`
4. Обновить страницу товара.

**Результат:** Вместо изображения товара отображается локальная картинка.

**Скринкаст:** https://drive.google.com/file/d/1T6CR1Y4kKbO0wdyneHJZaoxOrDy76Ag8/view?usp=drive_link

---

### Breakpoints — перехват и редактирование названия товара

**Цель:** Изменить название товара.

**Процесс:**
1. `Proxy` → `Breakpoint Settings` → Add:
   - Protocol: `https`  
   - Host: `www.wildberries.ru`
   - Port: `443`
   - Path: `/catalog/996072876/detail.aspx?targetUrl=MI`
   - Query: не указано
   - Request: ❌, Response: ✅
   - `Done`
2. Обновить сайт.
3. Charles перехватывает ответ. Во вкладке `Edit Response` → `JSON` / `HTML` → изменить название.
4. Нажать `Execute`.

**Результат:** Изменилось название товара на вкладке сайта.

**Скринкаст:** https://drive.google.com/file/d/1ojPJ9GBYvyHdrA_MBf74v_aGIn9wlZfM/view?usp=drive_link

---

### Rewrite — автоматическая подмена цены

**Цель:** Установить цену товара "2037.00" всегда как "1234.00".

**Процесс:**
1. `Tools` → `Rewrite` → Add:
   Add Location:
   - Protocol: `https`  
   - Host: `www.wildberries.ru`
   - Port: `443`
   - Path: `*`
   - Query: не указано
   - `Done`
   Add Rewrite Rule:
   - Type: `body`
   - Request: ❌, Response: ✅
   - (Match) Value: `203700`
   - (Replace) Value: `123456`
   - `Done`
2. Обновить сайт.

**Результат:** Цена товара отображается как 1234.00.

**Скринкаст:** https://drive.google.com/file/d/1fyYtFN-UQnRkz_3wCK8bk7mnUkrUZwy9/view?usp=drive_link

---

### Throttling — симуляция медленной сети

**Цель:** Проверить загрузку сайта при скорости 256 kbps

**Процесс:**
1. `Proxy` → `Throttling Settings` → Enable Throttling.
2. Выбрать preset: `56 kbps`.
3. Открыть главную страницу магазина.

**Наблюдения до Throttling (без лимита):**
- Страница загружается мгновенно (< 0.5 сек).
- Картинки и стили появляются все сразу.

**Наблюдения после включения Throttling:**
- **Поведение сайта:** Загрузка сильно замедлилась.
- **Картинки:** Подгружаются частями, видны пустые серые блоки.

**Скринкаст:** https://drive.google.com/file/d/1bU6y0J7JvJq4KJ4HtWzjxd0FP_2lmCBu/view?usp=drive_link
