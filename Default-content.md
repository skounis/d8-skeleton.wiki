## Quick start
Populate the installation with **Sample content**. 

1. Checkout the `work/default-content` branch
2. Install, see the [Readme](https://github.com/skounis/d8-skeleton/blob/master/README.md)
3. Enable `Default Content` module, and save
4. Enable `Sample Content` module

## Modules
- [Default Content](https://www.drupal.org/project/default_content)

### Generate content
- [Devel / Generate](https://www.drupal.org/project/devel)
- [Realistic Dummy Content](https://www.drupal.org/project/realistic_dummy_content)

## Prepare sample content 
Use a populated Drupal site and export the `UUID`s for `node`, `files`, `comments` with PHPMyAdmin. Create the [`.info.yml` file](https://github.com/skounis/d8-skeleton/blob/work/default-content/web/modules/custom/sample_content/sample_content.info.yml) of the module 

Export the content 
```
drush default-content:export-module MYMODULE
```

Where `MYMODULE` is the module where the `UUID`s are collected
