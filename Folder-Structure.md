# Folder Structure

As stated in the requirements, where it is required to use the [storefront](https://wordpress.org/themes/storefront/) theme and complete the tasks without modifying the theme itself, a child theme is needed. I have named it `storefront-child`.

```css
// storefront-child/style.css
/*
 Theme Name:   Storefront Child
 Theme URI:    https://hiamalif.com/storefront-child
 Description:  Child theme for Storefront
 Author:       Muhammad Nur Alif
 Template:     storefront
 Version:      1.0.0
*/ 
```

* assets: Contains all the assets (images, styles, scripts) used in the theme.
* inc: Includes various files for modular code.
* * custom-post-types: All custom post type registrations.
* * custom-taxonomies: All custom taxonomy registrations.
* * custom-widget: All widget registrations.
* * customizes: All customizations related to content/UI.
* * hooks: All hook functions.
* * meta-boxes: All meta box registrations.
* front-page.php: Custom home page template.
* functions.php: Contains all the functions, hooks, and asset inclusions for the theme.
* header.php: Custom header menu.
* page-campgrounds.php: Custom page for viewing campgrounds.
* page-weather-table.php: Custom page for the weather table widget, handling search with AJAX, and fetching data from the OpenWeather API.
* template-custom.php: Custom blank page template.