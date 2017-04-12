I'm more than happy to accept translations for any language.

### First steps
1. Go to the [main repository page](https://github.com/Guichaguri/BetterFps)
2. Navigate to `src/main/resources/assets/betterfps/lang`
3. Discover what is your translation code. It's formatted with [IETF language tag](https://en.wikipedia.org/wiki/IETF_language_tag) but all lowercase and using an underscore (`_`) instead of an hyphen (`-`), usually `language_country`
4. If you find a file with that name, follow the "Editing a translation", otherwise, follow "Creating a translation"

### Editing a translation
1. Open the file
2. Click on the "Edit this file" button (the pencil icon)
3. You can now follow "Translation formatting"

### Creating a translation
1. Click on the "Create new file" button.
2. Name it `language_country.lang` (E.g. en_us.lang)
3. Copy everything from `en_us.lang` and paste on your file
4. You can now follow "Translation formatting"

### Translation formatting
Each line is a translation string, everything before the equals sign (`=`) is the translation key (don't change these), and everything after it is the translation string (you should change these)

Lines starting with hashtag (`#`) are "comments", they don't do nothing other than to inform.

The first few lines are comments:
* The first line should have the language name (written in English)
* The rest of them should have the contributors names and contact (`Name - URL/Email`). If you are editing this translation, you might as well add your name in this list.

### Sending the translation
After you're done, you should send the translation through a [Pull Request](https://help.github.com/articles/about-pull-requests/) (PR)

If you don't know how to create a Pull Request, take a look at [Creating a Pull Request from a Fork](https://help.github.com/articles/creating-a-pull-request-from-a-fork/)