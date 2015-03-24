## Theme Anatomy

Themes in Nova NextGen provide far more granular control than previous versions of Nova. The biggest difference is that the NextGen core actually includes the base theme. Your own themes will simply extend that theme and override the classes you want. This provides more flexibility in the future, plus it reduces the amount of code theme developers have to maintain.

Themes are broken up into 3 distinct pieces: _design_, _components_, and the Theme class.

### Design

The `design` folder is where your presentation code will be stored. This includes CSS and images. Within the `design` folder, your stylesheets will be stored in a folder called `css`.

When it comes to creating your theme, the easiest place to start is by creating a `custom.css` stylesheet in `design/css`. When Nova sees that file, it will automatically include it _after_ pulling in the base theme. Now, all you need to do is override the classes you want to change.

For developers that want to take _complete_ control of their themes, you also have the option of creating a `style.css` stylesheet in `design/css`. When Nova sees that file, it will automatically include it, but will __not__ pull in the base theme. You'll be responsible for coding everything that Nova needs (outside of Bootstrap).

Speaking of Bootstrap...

Nova NextGen includes Bootstrap 3.3 by default. We let Bootstrap do most of the heavy lifting when it comes to the base presentation, including several of its components and its full grid system. For those who are more savvy with Bootstrap or want to make wholesale changes to the colors and/or components of Bootstrap, you can use the Bootstrap Customizer to create a custom Bootstrap stylesheet. Simply put the `bootstrap.css` stylesheet into your `design/css` folder and Nova NextGen will use that instead of pulling the default from the Bootstrap CDN.

__Note:__ putting the `bootstrap.js` file in your theme will have impact. Because Nova NextGen relies on many of the components in Bootstrap, we've chosen at this time to not allow overriding the Bootstrap JS file.

### Components

The `components` folder is where views you want to override are stored. Unlike previous versions of Nova, this isn't just limited to pages and Javascript. In Nova NextGen, you can override emails, error pages, Javascript, pages, partials, structures, style views, and templates. Much like previous versions of Nova, simply copy the file you want to override into the appropriate folder in your theme and make your changes. You can see all of the base components in `nova/views/components`.

When it comes to structure files, it is our recommendation that you do __not__ override the structure files. If you do override the structure files, you'll need to be aware of any and all changes made to the core structure files so it doesn't break Nova.

As for template files, you're free to override those to build your HTML structure into what you want.

### Theme Class

Another major change in Nova NextGen is how themes are actually rendered. In previous versions of Nova, the controllers did all of the rendering, meaning that it was difficult to make any changes to significant pieces of Nova's skins without altering the core or going to extraordinary lengths. In NextGen, we've made it much easier to make changes to how different components are built up. By default, Nova NextGen will spin up a Theme class from the core that provides all the "instructions" for how to build up the individual components that make up a theme. You can, however, create your own Theme class in your skin folder and override any of those methods to take control of how pieces are built up.

This new way of building up the theme components gives theme developers _ultimate_ control to tweak and change things to their liking that only impact their own skin.

#### Option 1: Extend the Base Theme

The first option (and easiest) is to extend the base Theme class and just make the modifications you want to the class.

```php
<?php

use Nova\Foundation\Themes\Theme as BaseTheme;

class Theme extends BaseTheme {}
```

Then, if you wanted to change how menus are pulled and passed along to the theme, you could do something like this:

```php
<?php

use Nova\Foundation\Themes\Theme as BaseTheme;

class Theme extends BaseTheme {
    public function menu(Page $page)
    {
        // Do something here...
    }
}
```

You can even retain the work being done by the base Theme class and make changes before or after that by calling the parent method:

```php
parent::menu($page);
```

#### Option 2: Implement the `Themeable` and `ThemeableInfo` Interfaces

The more advanced option is to start from scratch with your Theme class. The only requirements about that is that the class __must__ implement the `Themeable` and `ThemeableInfo` interfaces. (Nova will actually check to make sure the Theme class does, and if it doesn't, throw an exception.)

```php
<?php

use Nova\Foundation\Themes\Themeable;
use Nova\Foundation\Themes\ThemeableInfo;
use Illuminate\Contracts\Foundation\Application;

class Theme implements Themeable, ThemeableInfo {
    public function __construct($themeName, Application $app)
    {}

    ...
}
```

This involves far more work, but it gives you the ability to control absolutely everything about how the theme is built up.

## Miscellaneous

### Menu Types

There are 2 types of menus available in Nova NextGen: classic and combined.

The classic menu works the same as previous versions of Nova. There are two separate pieces: a main menu and a sub menu. In order to get the classic menu working in your theme, you only have to change your template to include the `$menuMain` and `$menuSub` variables where you want them.

The combined menu pulls the sub menu into dropdown menus underneath the main menu. You don't need to do anything to get the combined menu working as its the default option in the template file that comes out of the core. (For the curious, there's a third menu variable, `$menuCombined`, which handles building and displaying that menu.)

### Web Fonts

Nova NextGen utilizes web fonts from [Google Fonts](http://google.com/fonts). By default, Nova NextGen includes Roboto and Roboto Slab for use throughout, but you aren't limited to those fonts. If there are different fonts you'd like to use in your theme, you can override the `fonts` partial and include the fonts there. Then, you can reference those font families in your stylesheet(s).

### Icon Fonts

Nova NextGen utilizes an icon font throughout the system. Icon fonts provide better rendering on high definition displays and provide theme developers with more control over the icons without needing to create new graphical assets all the time. Anything you can do with text with CSS, you can do to icon fonts. By default, Nova NextGen includes some icons from the Material Design icon font. If there's a different icon font you'd like to use in your theme, you can create an `icons.css` stylesheet. In the stylesheet, you would reference your icon font and the necessary classes. For an example of what an icon font stylesheet looks like, you can see `nova/views/design/css/base.icons.css`.