### Register
```
Request: /api/register
Method: POST
Params: { "Email": "", "Password": "", "Username": "" }
Return: { "Token": "", "uId": 0 }
```

### Login
```
Request: /api/login
Method: POST
Params: { "Email": "", "Password": "" }
Return: { "Token": "", "uId": 0 }
```

### Search
```
Request: /api/search?query={Query}&type=0
Method: GET
Header: Authorization - {Token}
Return: Music Array

---------Type---------
0 - SoundCloud
1 - VK
2 - Yove
3 - All
----------------------
```

### Play
```
Request: /api/play?file={FileId}&uid={Id User file}
Request: /api/play?url={URL} (Other Sites)
Method: GET
Header: Authorization - {Token}
Return: Music
```

### Images
```
Request: /api/images?file={Cover}
Request: /api/images?url={URL} (Other Sites)
Method: GET
Return: Image
```

### Add Music
```
Request: /api/music?type=0
Method: POST
Header: Authorization - {Token}

---------Type---------
0 - Yove Other Sites | { "URL": "", "Artist": "", "Title": "", "Cover": "" }
1 - Yove | { "uId": 0 (От кого добавляет), "FileId": "", "Artist": "", "Title": "", "Cover": "" }
2 - Yove Playlist | {"uId": 0 (От кого добавляет) ,"Author": "","Title": "","Cover": "","List": [{"FileId": "","Artist": "","Title": "","Cover": ""}]}
3 - VK Music | { "URL": "" }
4 - VK PlayList { "URL": "" }
----------------------
```

### Get Music / Playlist
```
Request: /api/music?type=0&uid=0
Method: GET
Header: Authorization - {Token}
Return: Music / Playlist Array

---------Type---------
0 - Music
1 - Playlist
----------------------
```

### Get Likes
```
Request: /api/likes?file={FileId}&uid={Owner Id}
Method: GET
Header: Authorization - {Token}
Return: Array User Id
```

### Get Unlikes
```
Request: /api/unlikes?file={FileId}&uid={Owner Id}
Method: GET
Header: Authorization - {Token}
Return: Array User Id
```

### Set Likes
```
Request: /api/likes?file={FileId}&uid={Owner Id}
Method: POST
Params: { "Email": "", "Password": "" }
Header: Authorization - {Token}
Return: null
```

### Set Unlikes
```
Request: /api/unlikes?file={FileId}&uid={Owner Id}
Method: POST
Params: { "Email": "", "Password": "" }
Header: Authorization - {Token}
Return: null
```

### Error Codes

| Code | Value |
| ------ | ------ |
| 11001 | Ошибка API |
| 11002 | Указана плохая ссылка |
| 11003 | Музыка уже существует |
| 11004 | Не удалось найти музыку |
| 11005 | Ошибка доступа к странице ВК |
| 11006 | Файл слишком большой |
| 11007 | Ошибка загрузки музыки |
| 11008 | Не удалось скачать музыку |
| 11009 | Не авторизованы |
| 11010 | Уже авторизованы |
| 11011 | Указан неверный тип |
