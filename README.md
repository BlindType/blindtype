# blindtype — пошаговая публикация на GitHub Pages

## 1. Что загружать
Загрузите **содержимое папки deploy** в корень репозитория, то есть файлы:
`index.html`, `styles.css`, `app.js`, `manifest.json`, `sw.js`, `icon.svg`,
`.nojekyll`, `README.md`. Не загружайте саму папку `deploy` как вложенную.

Файл `index.html` самодостаточный: CSS и JS встроены в него, поэтому тёмный
интерфейс отобразится корректно, даже если внешние файлы не загрузились.

## 2. Создание репозитория
1. Войдите в GitHub → **New repository**.
2. Repository name: например `blindtype` (латиницей, без пробелов).
3. Visibility: **Public** (для бесплатного GitHub Pages).
4. Не ставьте галочки «Add a README», «.gitignore», «license» — папка пустая.
5. **Create repository**.

## 3. Загрузка файлов через сайт (без Git)
1. На странице репозитория нажмите **Add file → Upload files**.
2. Перетащите туда все файлы из папки `deploy`.
3. Нажмите **Commit changes**.

## 4. Альтернатива — через Git
```
git clone https://github.com/ВАС/blindtype.git
cd blindtype
# скопируйте содержимое deploy сюда
git add .
git commit -m "blindtype PWA"
git push
```

## 5. Включение GitHub Pages
1. Репозиторий → **Settings** → **Pages**.
2. Build and deployment → Source: **Deploy from a branch**.
3. Branch: **main** (или `master`), папка: **/(root)** → **Save**.
4. Через 1–2 минуты откройте
   `https://ВАС.github.io/blindtype/` — обязательно со слешем на конце.

## 6. Проверка приложения
1. Откроется экран **АВТОРИЗАЦИЯ**. Перейдите на вкладку **РЕГИСТРАЦИЯ**,
   введите **e-mail**, на который хотите получать код, и пароль
   (от 6 символов), повторите пароль, нажмите **СОЗДАТЬ АККАУНТ**.
2. Откроется экран **ПОДТВЕРЖДЕНИЕ E-MAIL**. Проверьте указанную почту:
   Firebase пришлёт письмо, в котором шестизначный код указан в первой строке
   после «Hello». Введите код и нажмите **ПОДТВЕРДИТЬ**. Код действует
   15 минут; для нового кода используйте кнопку **ОТПРАВИТЬ КОД ПОВТОРНО**.
3. Пройдите занятие, обновите страницу — вы останетесь в аккаунте,
   история и достижения сохранятся.
4. Откройте страницу на другом компьютере или в другом браузере и войдите
   с тем же e-mail и паролем — весь прогресс подхватится из Firebase.
5. Проверьте **ВЫЙТИ ИЗ АККАУНТА** в разделе «Настройки» и повторный вход.

## 7. Если интерфейс выглядит как обычный белый текст
- Нажмите **Ctrl+F5** (жёсткая перезагрузка).
- DevTools → **Application** → **Service Workers** → **Unregister**, обновите.
- DevTools → **Network**: проверьте, что страница открылась по `https://`,
  а не `file://`, и что нет 404 у `index.html`.
- Убедитесь, что загружен файл именно из папки `deploy`, а не из исходной
  папки проекта, и что он называется точно `index.html`.

## 8. Как работают данные
- Учётные записи и пароли хранятся в **Firebase Authentication**.
- Прогресс (история, достижения, настройки) хранится в **Cloud Firestore**
  в документе `profiles/{uid}`.
- Доступ к документу есть только у его владельца: правила Firestore
  проверяют `request.auth.uid == uid`.
- IndexedDB `blindtype_db` и localStorage остаются только локальным
  офлайн-кэшем: приложение работает и без сети, а при появлении связи
  данные синхронизируются с облаком.
- Вход с любого компьютера выполняется по e-mail и паролю. Пароль
  сохраняет Firebase; в исходном коде его нет.
- Доступ к тренировкам открывается только после подтверждения адреса.
  Письмо с шестизначным кодом отправляет Firebase Authentication на e-mail,
  который пользователь указал при регистрации. Перед отправкой код временно
  записывается в displayName профиля, поэтому в стандартном письме Firebase
  он виден в строке «Hello 123456»; после отправки имя профиля
  восстанавливается. В Firestore хранится только хеш кода с солью в документе
  `verificationCodes/{uid}`; после совпадения код удаляется, а в профиль
  записывается признак `verified`.

## 9. Проект Firebase уже настроен
В `app.js` заполнен объект `FIREBASE_CONFIG` проекта `blindtype-app`:
включён вход **Email/Password**, создана база Firestore в Production mode,
опубликованы правила доступа к `profiles/{uid}` и `verificationCodes/{uid}`.
Дополнительно ничего настраивать не нужно.

Если вы создаёте собственный проект Firebase, последовательность та же:

1. console.firebase.google.com → Создать проект.
2. Authentication → Sign-in method → включите **Email/Password**.
3. Firestore Database → Create database → Production mode.
4. Project settings → Your apps → Web app → скопируйте firebaseConfig.
5. Firestore → Rules → опубликуйте правила:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /profiles/{uid} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
    match /verificationCodes/{uid} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

После изменения конфига пересоберите папку `deploy` и залейте её заново.
Web-ключ Firebase является публичным — это не секрет; защита данных
обеспечивается правилами Firestore, а не сокрытием ключа.

Если вход на GitHub Pages выдает ошибку домена, добавьте адрес своей
страницы (например, `ВАС.github.io`) в Authentication → Settings →
Authorized domains. Для входа по e-mail/паролю этого обычно не требуется.

## Важно
Не открывайте страницу через `file://` — service worker и база данных
могут работать некорректно. Только HTTP/HTTPS, GitHub Pages подходит.
