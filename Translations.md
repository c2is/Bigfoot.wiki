Editable translations for Front-Office
======================================

In order to make translations editable in the administration interface, Bigfoot implements a DatabaseLoader that loads translations from the database into your sf2 application.

From this need to allow the end-user to edit the translations used on their website arises a non-trivial problem that Bigfoot tries to address: which translations are used on the website is code-dependent (and therefore versioned and evolving with the application), and their value is environment dependent (end-users might edit values in production environment, this editing may not be replicated into your test / dev environments). It makes it difficult to merge existing translations with new translations without a potential loss of data in production environment.

To address this, Bigfoot manages translations this way:
- Yaml files describe a comprehensive list of the translations used in the applications and their default value
- Actual values are stored in database and are not updated if the value of an existing translation changes in the yaml files

This allows a repository of translations used in the application to be maintained in files (and versioned with the rest of the code), without any risks of loosing data edited by the end-user.
When new translations are added, they are added in the database with their default values defined in the yaml files. When translations become obsolete and are deleted from the yaml files, they are removed from the database aswell.

In the administration interface, translations cannot be added or deleted. Pluralization is handled by displaying one field for each plural case used for each given translation.

The translation entity, additionally to the translation name, domain and value, has a plural and multiline property that are used in the administration interface to split the translation value into multiple field if the translation is pluralized, and to display a textarea rather than a text input if the value is expected to have line breaks.

It also defines a category for translations, in order to provide a way to filter through the translations in the administration interface. The category is derived from the translation name: it's a substring from the first character to the 2nd dot character in the translation name. For example the category for a translation named "form.user.name.label" would be "form.user".

The Yaml repository files 
-------------------------

A sf2 command does the synchronization between the yaml files and the database:

    php app/console bigfoot:labels:sync

This command should be called everytime a new version of the application is deployed. A --overwrite (shortcut -o) option allows to overwrite values into the database (default is false: values in database are never overwritten).
This command expects yaml files to be named after a category (two words separated by a dot). If the file name can be used as a category, it will be used as a prefix for all translations inside the file.

For example, with the files:

    #app/Resources/translatable_label/form.user.yml
    name.label:
        domain: "messages"
        value:
            fr: "Nom"
            en: "Name"
        plural: false
        multiline: false
        description:
            fr: "Ma description"
            en: "My friendly description"

    #app/Resources/translatable_label/form.search.yml
    search.label:
        value: "Search"

Those would translate into two translations named "form.user.name.label" and "form.search.search.label".
Allowed parameters for each translations are:

- domain (optional, defaults to "messages") 
- plural (optional, defaults to false)
- multiline (optional, defaults to false)
- description (optional, if array, expects an associative array with locale => value, if string, will be used for the main locale of the application)
- value (required, if array, expects an associative array with locale => value, if string, will be used for the main locale of the application)

Another command does the opposite and creates yaml files from existing translations in the database:

    php app/console bigfoot:labels:extract

Default behaviour is to not overwrite any existing file unless --overwrite option is given.
This command can try to guess if each translation is pluralized or has line breaks with the --plural and --multiline options (-p and -m respectively).

Translations from database
--------------------------

To enable the Bigfoot database loader for translations, you must create .db files in the /app/Resources/translations repository.
You should create a file for each domain and each locale you use in your translations, for example:

- messages.en.db
- messages.fr.db
- validators.en.db
- validators.fr.db