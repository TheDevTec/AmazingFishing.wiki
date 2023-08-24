> Can I translate?

You can translate almost everything! All translation files are located in the `plugins/AmazingFishing/Translations` folder.

Currently translated into two languages. You can create translations to your language if you want.

## On server translation

You can translate all messages from the `plugins/AmazingFishing/Translations` folder. You can use the [`en.yml`](https://github.com/TheDevTec/AmazingFishing/blob/remaster/resources/Translations/en.yml) translation as a template and create your translation file. You need to change the `translation_file` setting in `Config.yml`.

## Menu translation

### Title translation

You can translate GUi titles. Just do:
```yml
# This item is from the main.yml menu
title:
  # English title translation
  en: "Fishing menu"
  # Czech title translation
  cs: "Rybářské menu"
```

If you then change the `translation_file` setting in `Config.yml` to **cs**, the Czech title translation will be used.

### Item translation

You can translate menu items. You can even create different items for each language.
If you want to translate an item into more than one language, you need to separate everything related to the appearance of the item into different sections (by language).

##### Example:

```yml
# This item is from the main.yml menu
items:
  index:
    position: 11
    opens: "index"
    # English translation:    
    en:
      displayName: "&bIndex of fish"
      type: PAPER
      lore:
      - "&fOpens menu where you can find a list of all fishes"
      - ""
      - "&7Click to open"
    # Czech translation
    cs:
      displayName: "&bAtlas ryb"
      type: PAPER
      lore:
      - "&fOtevírá menu kde naleznete seznam všech dostupných ryb"
      - ""
      - "&7Klikni pro otevření"
```

If you then change the `translation_file` setting in `Config.yml` to **cs**, the Czech item translation will be used.





***

## Community translation

> You can create a new community translation here on GitHub.

Use *English* translation ([`en.yml`](https://github.com/TheDevTec/AmazingFishing/blob/remaster/resources/Translations/en.yml)) as a template. You then need to go to [Translations folder](https://github.com/TheDevTec/AmazingFishing/tree/remaster/resources/Translations) here on GitHub.

### Create a new file
> The file type must be `.yml` and the name should represent the language.

![obrazek](https://github.com/TheDevTec/AmazingFishing/assets/57571924/e6e05b01-2464-4dc0-9658-94a2b9497e0f)

### Fork this repository

![obrazek](https://github.com/TheDevTec/AmazingFishing/assets/57571924/76897239-f9ba-42ab-ac48-bac556a7f828)

### Name the file and copy the content from `en.yml`

![obrazek](https://github.com/TheDevTec/AmazingFishing/assets/57571924/863aade9-c8be-40ec-8cad-a2ba0129c774)

### Commit changes

After you are done you need to `Commit changes`. 

![obrazek](https://github.com/TheDevTec/AmazingFishing/assets/57571924/fbf2813d-2e20-4683-8ac1-ee3e44de1bf7)

You can then provide some meaningful descriptions and Commit messages. After that, you need to `Propose changes`

![obrazek](https://github.com/TheDevTec/AmazingFishing/assets/57571924/ac13cde0-9303-4998-af12-cecf928cc01a)


### Create a pull request

After that, you can finally `Create pull request`

![obrazek](https://github.com/TheDevTec/AmazingFishing/assets/57571924/55715643-eaab-4edd-9d59-bd1e1741e4c1)

You can then provide an official description and confirm a `pull request`. 

GitHub users can then see your changes and discuss them. We will then accept your request and that's it. In the next update, your translation will be available!
