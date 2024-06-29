# 资源

***

## 资源获取方法
![415](https://github.com/QuartzQuincy2019/GGGGS/assets/79129150/d46161aa-6602-43d9-afce-9c410de4fc8d)
1. 在每一个版本的 **`release`** 末尾：
1. 展开 **`Assets`** 箭头。
1. 点击 **`Source code (zip)`** 下载源代码压缩包。   
1. 将压缩包整体解压缩即可。
## 资源使用方法
**用主流浏览器打开文件 `GGGGS.html` 。**
## 注意事项
**下载的资源，在手机上无法运行！手机无法运行！手机无法运行！ `GGGGS.html` 只能在计算机的浏览器上运行。**   
**如果要在手机上使用GGGGS，请移步[**手机端使用入口**](https://quartzquincy2019.github.io/GGGGS/GGGGS.html)**
**下载的源代码是 `release` 对应版本的源代码，无需担心版本不对应。**
## 资源介绍
压缩包中是 **`GGGGS`** 的一切源代码，包括其中的图片、媒体文件。
### 文件结构
* `GGGGS.html`：主文件。
* `README.md`：说明文件。
* `css`：层叠样式表目录。存放所有CSS文件，控制界面显示样式。
* `js`：JavaScript目录。**核心目录**，存放所有JS文件，控制网页中所有逻辑的实现。
* `fonts`：字体目录。存放需要的特殊字体。
* `img`：图像目录。存放角色肖像、横幅背景图片。
* *`mus`：音乐目录。存放音乐媒体。(已废弃)*
#### img
* `p_<characterName>`：角色肖像图片。`<characterName>`为角色的**识别名**。
* `w_<characterName>`：角色立绘图片。
* `n_<characterName>`：角色名片图片。
* `Weapon_<weaponName>`：武器图片。
* `Banner_<version>`：横幅图片。`<version>`为游戏的版本。
* `transparent.png`：透明。用于替代“自定义卡池”下的横幅。
#### js
* `database.js`：数据库。存放角色信息、卡池信息。
* `core.js`：核心。存放核心函数。
* `wish.js`：祈愿。主要为祈愿逻辑。
* `card.js`：卡片。主要控制角色卡片生成和移动。
* `apply.js`：应用。与所有祈愿功能的实现有关。
* `skin.js`：皮肤。控制皮肤操作。
* `display.js`：显示。控制某些附件和元素的显示。