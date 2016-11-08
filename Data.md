Grabs a random entry from the blog-titles object in the blog-titles.yml file in the data directory.
```php
<?php printData('blog-title'); ?>
```

Grabs the site name from the site name variable in the global.yml file in the data directory.
```php
<?php printData('global', 'site-name'); ?>
```

Grabs a random entry from the title object within the blog object in the blog.yml file in the data directory.
```php
<?php printData('blog', 'title'); ?>
```

Grabs the first (starts from 0) title from the title object within the blog object in the blog.yml file in the data directory.
```php
<?php printData('blog', 'title', 0); ?>
```

Grabs the second (starts from 0) author from the author object within the blog object in the blog.yml file in the data directory.
```php
<?php printData('blog', 'author', 1); ?>
```

Grabs the second (starts from 0) blog title from the blog-title object in the blog-titles.yml file in the data directory.
```php
<?php printData('blog-title', 1); ?>
```

Loop through prices and show a discounted amount.
```php
<?php for($i=0; $i<10; $i++) : ?>
    Was: &pound;<?php printData('price', $i); ?>
    Now: &pound;<?php echo getData('price', $i) * .8; ?>
    Save: &pound;<?php echo getData('price', $i) * .2; ?>
<?php endif; ?>
```