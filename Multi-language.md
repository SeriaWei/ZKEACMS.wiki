## Default Language
The application default language is Chinese, change the culture code to `en-U`S to use English in `appsettings.json`
```
"Culture": {
  "Code": "en-US"
}
```
## Translate
You can translate some text to default language by use `@L("Text")` in razor. Then go to `/admin/Language` to add translation. All the translations are in `Language` table.

## Multi-language
Only **Enterprise Edition** can build multi-language web site.

#### Enable multi-language
Go to `/admin/CultureSetting/Config` page to enable multi-language:

![image](https://user-images.githubusercontent.com/6006218/49063902-ee5bc880-f253-11e8-9d0f-31ba71678cb4.png)

Then you can translate text to multi-language `/admin/Language` and can create multi-language pages, articles, products, other contents:

![image](https://user-images.githubusercontent.com/6006218/49063986-41ce1680-f254-11e8-812f-9d5b12afdf29.png)
