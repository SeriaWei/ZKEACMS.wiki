# Why Enterprise Edition
* Community Edition is under GNU General Public License v3.0, use commercial license to keep your source code private.
* Enterprise Edition has a better user experience when you design the page.
* Enterprise Edition is more powerful, better performance, multi-language support, edit style/picture/text/template online etc.
* Enterprise Edition is support `Theme Template`. You can add `Razor` views or `Fluid` views to the theme, so it can provide different HTML Structure by different theme.

The following videos will help you know the Enterprise Edition:
* https://v.vuevideo.net/share/post/5481323210292563522
* https://v.vuevideo.net/share/post/-639458500689997299
* https://v.vuevideo.net/share/post/7761412908248591201
* https://v.vuevideo.net/share/post/2774403749855987239
* https://v.vuevideo.net/share/post/779279774519648270

# Price / Purchase

| Edition | Price | Action |
|:-------------|:-------------:|:------:|
| Community | Free | |
| Enterprise |    **$1499.00USD**   | [![](https://user-images.githubusercontent.com/6006218/49075632-1eb25f80-f272-11e8-8b12-20b9655fa88e.png)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=T2RNQZ5QPGUY6) |
| Multi-tenant solution | **$2299.00USD** | [![](https://user-images.githubusercontent.com/6006218/49075632-1eb25f80-f272-11e8-8b12-20b9655fa88e.png)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=3XLQE9T5WECPQ) |
# Procedure
You can contact us(seriawei@outlook.com) before placing the order. 
After you have completed the payment, please send the 'receipt' to us(seriawei@outlook.com), it can help us to confirm the order. Then we will send you an unique private SSH Key(Putty Key), then you can use this SSH Key to clone the code. 
 
You can use this putty key to clone the repository or upgrade the code to latest version whenever you want if you keep the putty key private. 
 
The multi-tenant solution is dependent on the Enterprise Edition. So if you purchase the multi-tenant solution will also get the enterprise edition, no need to buy the enterprise edition again. And multi-tenant solution also include all site templates what we have build(http://www.zkea.net/zkeacms/sites).

# Commercial use 
And commercial use is allowed. After purchase the license, you can add custom branding, logos and copyright, add/change features and then publish as your own product and sell it.

# Limitation 
Not many limitation with the enterprise license, but must keep the source code private. Installations is not limited, number of developers is not limited.

# Resources
All plugins are included in the Enterprise Edition. After you have purchase the enterprise license, We will provide an account for you to download resources on the website.
* **Themes**: http://www.zkea.net/zkeacms/theme
* **Section Templates**: http://www.zkea.net/zkeacms/templates

So, if you purchase the multi tenant license, there will be three repositories available to you:
1. Multi-tenant Edition: `git@gitee.com:seriawei/ZKEACMS.Colony.git`
2. Enterprise Edition: `git@gitee.com:seriawei/ZKEACMS.Ultimate.git`
3. Sites templates: `git@gitee.com:seriawei/zkeacms-sites.git`

# Clone Repository
### Windows
Use `git bash` to clone the repostories with SSH private key:
```
$ ssh-agent bash
```
```
$ ssh-add /e/{yourkey}
```
```
$ git clone git@gitee.com:seriawei/ZKEACMS.Ultimate.git
```
Or use TortoiseGit to clone the repositories with the putty key:

![](https://user-images.githubusercontent.com/6006218/48926839-49b45080-ef0c-11e8-9b5a-9edd3b0a0719.png)

### Linux / macOS
Change the file permission if need:
```
$ chmod 600 {yourkey}
```
Linux like CentOS, Ubuntu etc. should use bash as agent
```
$ ssh-agent bash
```
$ Clone the repositories with the SSH private key:
```
$ ssh-add {yourkey}
```
```
$ git clone git@gitee.com:seriawei/ZKEACMS.Ultimate.git
```