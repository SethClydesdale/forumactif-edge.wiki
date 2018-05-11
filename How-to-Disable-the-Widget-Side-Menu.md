Forumactif Edge displays the widgets in a collapsible side menu, so that they're easily accessible and don't take up space on your forum. If you don't prefer this feature, this article will help you disable it. Just follow the instructions below.

Go to **Admin Panel > Display > Color > CSS stylesheet** and then paste one of the groups of CSS rules into your stylesheet, depending on the position of your widgets.

### My widgets are on the...
- [Left](#left)
- [Right](#right)
- [Left and Right](#left-and-right)


### Left
Paste this code into your stylesheet if your widgets are on the **left**.

```CSS
.widget_menu, .module_column_title { display:none; }
#fa_sticky_nav_button { display:block; }
 
#left .module_inner { position:static; }
#left {
  position:static;
  float:left;
  margin-left:-306px;
  background:none;
}
 
#content { margin-left:306px; }
#main {
  width:100%;
  float:left;
}
```


### Right
Paste this code into your stylesheet if your widgets are on the **right**.

```CSS
.widget_menu, .module_column_title { display:none; }
#fa_sticky_nav_button { display:block; }
 
#right .module_inner { position:static; }
#right {
  position:static;
  float:left;
  margin-left:6px;
  background:none;
}
 
#content { margin-right:306px; }
#main {
  width:100%;
  float:left;
}
```


### Left and Right
Paste this code into your stylesheet if your widgets are on the **left** AND **right**.

```CSS
.widget_menu, .module_column_title { display:none; }
#fa_sticky_nav_button { display:block; }
 
#right .module_inner, #left .module_inner { position:static; }
#right { margin-left:6px; }
#left { margin-left:-306px; }
#right, #left {
  position:static;
  float:left;
  background:none;
}
 
#content {
  margin-right:306px;
  margin-left:306px;
}
  
#main {
  width:100%;
  float:left;
}
```