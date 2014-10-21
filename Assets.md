Assets in Bigfoot
=================

Most of Bigfoot lives in bundle inside the vendor/ directory of your project. Because of this, your administration interface won't have any styles or javascripts until you do the assets:install sf2 command to have the framework copy the content of the public directories in every bundle into your web directory for them to be available for display.

Use php app/console assets:install --symlink to have sf2 create a symlink instead of hard copy those files, so you don't have to execute this command everytime something changes.

    php app/console assets:install --symlink

But that's not everything. Bigfoot uses assetic to manage assets inclusion into the HTML. This is done by adding them into the assetic configuration. Every Bigfoot Bundle that needs to load assets into the administration interface has an assets.yml file in their Resources/config directory.

![Bundle assets configuration](http://i61.tinypic.com/dglyiq.png)

The assets.yml file should be included into the admin config file (app/config/config_admin.yml) of your application, so that each bundle can add its assets to the assetic configuration. You can add your own assets in that same configuration aswell, and it'll be merged with the Bigfoot conf and included into the administration interface.

    #app/config/config_admin.yml
    imports:
        - { resource: "@BigfootDefaultThemeBundle/Resources/config/assets.yml" }
        - { resource: "@BigfootNavigationBundle/Resources/config/assets.yml" }
        - { resource: "@BigfootCoreBundle/Resources/config/assets.yml" }

    assetic:
        assets:
            admin_js:
                inputs:
                    - '@ApplicationBundle/Resources/admin/js/custom.js'

Additionally, you will need to execute php app/console assetic:dump --env=admin command to properly generate the final css / js files used by the administration interface. We recommand not using the assetic controller because of an issue with assetic variable handling at the time of writing this documentation.

    php app/console assetic:dump --env=admin