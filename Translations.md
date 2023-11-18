# Translating Bismuth

Bismuth provides translation files to customise the different forms of text that are used within the mod.

These translation files also store module information, such as AutoGG messages. As such, it isn't recommended
to delete these files without backing them up first.

## Contents

There's a lot of information in this document, so heres a quick run down and table of contents.

> [!NOTE]
> The guidelines outlined in this document are only required to be followed when submitting translations
> to the official Bismuth repository for inclusion into the mod. However, you still must not translate
> key, table or file names.

<details>
<summary>Quick TL;DR.</summary>

DO:

- Follow naming schemes (and correctly adding country and region).
- Use proper grammar, punctuation, and spelling.

DON'T:

- Use slang, potentionally obscene or offensive content, or socially-unacceptable words or phrases.
- Use a translation service (like Google Translate).
- Translate comments, key names, table names or file names.
</details>
<br />

### Table of Contents

- [Default translations (and auto switching translations)](#default-translations)
- [What you can translate (including what you can't)](#what-you-can-translate)
- [How to translate (and a file format explanation)](#how-to-translate)
- [What you should translate (and what you shouldn't)](#what-you-should-translate)
- [Translation guidelines (only for official translations)](#translation-guidelines)
- [Submitting translations to the official repository](#submitting-translations-to-the-offical-repository)
  - [Prerequisites](#prerequisites)
  - [How to fork Bismuth](#how-to-fork-bismuth)
  - [Adding your translations](#adding-your-translations)
  - [Finally, creating a Pull Request](#finally-creating-a-pull-request)

## Default translations

By default, Bismuth uses the _English (United States)_ translation. This translation is also used as a fallback
if the translation selected doesn't contain the required text.

Bismuth should automatically change the selected translations based on what your Minecraft game is set to.
E.g. if your Minecraft's language is set to French, then Bismuth will change it's translations to French.

The above feature can be toggled on and off in the translation settings. These can be found in the Right-Shift
UI editor, or in your `.minecraft/config/bismuth/lang/lang.toml` file.

## What you can translate

The complete list of text that you can translate in Bismuth are as follows:

- UI elements
- Chat messages
- Command metadata (names, descriptions)
- Keybind names
- Discord presence information

And the list that you cannot translate are as follows:

- Game log messages (e.g. exceptions, debug information)
- Default Minecraft text (change your game language instead)
- Other mod text (change your game language, or contact the mod author)

## How to translate

Bismuth stores it's translations (as well as module configs) in the [TOML](https://toml.io) file format. Below is a
quick example of a TOML file.

<details>
<summary>Example of a TOML file</summary>

```toml
# This is a comment
# Comments are prefixed with a hashtag (#) and are ignored when parsing the Bismuth translations.
someKey = "Some value!" # This is a string, and is what you'll be using for most of Bismuth's translations.
awesomeIntegerValue = 42 # Integers are numbers. If a number is prefixed with "0x", it's a hexadecimal number.
usefulBoolean = true # Booleans are true/false values (yes/no)

usefulBoolean = false # Duplicate keys aren't allowed, and will cause issues.

# Some translations use tables to store more information.
# These are prefixed with [tableName] on a new line.
# These cannot be duplicated more than once, or it'll cause issues.
[subTable]
coolValue = "Some cool text!"

# This is a sub-table of the `subTable` table.
# Sub-tables are prefixed with the parent table's name.
[subTable.evenMoreSubTables]
lorem = "Ipsum"
someKey = "I've ran out of names and values lmao"
```

</details>
<br />

As mentioned in the example, you'll be mostly working with strings (or text) in Bismuth's translations.
These strings must be surrounded by double quotes (`"`). If you wish to use a double quote in your translation,
simply prefix it with a backslash (`\`) to escape the quote.

## What you should translate

Heres a list of things that you shouldn't translate in Bismuth:

- Key names (e.g. `usefulBoolean` from the above example),
- ...table names,
- ...and file names.
  - These are used internally by Bismuth, and the mod will use the fallback translation if it can't find the key.
- Comments (e.g. `# this is a cool comment!`).
  - The file needs to be able to be read by a human, and should always be in English.
- Table names (e.g. `subTable` or `subTable.evenMoreSubTables`)
  - See they key names reason above.

## Translation guidelines

> [!IMPORTANT]
> These guidelines must be followed in order for your translation to be accepted into Bismuth's repository.
> If you are translating locally for only yourself, or a group of friends, these are reduced to only needing
> to follow the list of things you shouldn't translate from above.

When translating Bismuth, there are some guidelines you must follow:

- Do not translate anything that is in the above list.
  - Otherwise Bismuth won't be able to load the translations correctly.
- Do not use foul or socially unacceptable language.
  - This can offend certain people or groups.
- Do not submit obscene or offensive material.
  - Same as above.
- Use correct punctuation, grammar and spelling.
- Do not use slang.
  - This can cause confusion if it's not widely known.
- Do not use a translation service such as Google Translate.
  - These often contain problems and are not reliable.

## Selecting a translation tag / name

Before you begin translating, you should select a translation tag and name. Make sure these are in titlecase and
still conform to the guidelines listed above.

### Translation tag (or country and language)

First, you must choose a translation tag. A translation tag contains two parts: the language name (e.g. French), and
the country. The country of a translation tag is optional, and can be removed from the `info.toml` file if it's not
required.

Each part of the tag should be a max of 3 characters (this can be ignored for joke translations), and should be combined
with an underscore (`_`). An example translation tag for `English (Australia)` is `en_AU`, where `en` is for English and `AU` is for Australia.

If the translation should have a region, you should use the format of `language_REGION`.

### Translation name

A translation name also consists of two parts: the native name, and the English name. The name of the translation is
in the format of `Native Name (English Name)`. An example for French is `Français (French)`.

If the translation doesn't have a native name (such as a joke translation), then that can be left blank.
For derivatives of English, you should list the country of the translation. E.g. `English (Australia)`.

### Submitting translations to the official repository

Once you have completed translating to your desired language, you can optionally request for these translations to
be included into Bismuth's source code. This allows all users of the mod to use the language that you translated!

#### Prerequisites

Before you submit your translations to us, you should first confirm that you have followed the [translation guidelines](#translation-guidelines).

You will also need:

- A GitHub account (obviously)
- A fork of the Bismuth repo, that you have uploaded your translations into.
  - You should upload your translations into the `src/main/resources/lang/{LANGUAGE_TAG}` folder.
    You'll need to make this folder. If you're editing existing translations, it should already
    exist.
  - Follow the guide below on how to fork the repository if you're new to GitHub.

#### How to fork Bismuth

Forking a repository on GitHub is as simple as 3 steps:

1. Naviate to https://github.com/flerouwu/Bismuth/fork.
2. Select an owner (normally, you should use your account), and tick the "Copy the `main` branch only" checkbox.
3. Click "Create fork".
      <details>
      <summary>Screenshot of fork creation page on GitHub.</summary>

   ![Screenshot of fork creation page on GitHub.](https://github.com/flerouwu/Bismuth/assets/67294530/cb562ed7-c476-427f-b70c-e8b5ea50865c)

      </details>
   <br />

#### Adding your translations

Once you have created your fork, you can begin to upload your translations.

> [!CAUTION]
> When you submit a commit on GitHub, your account's email will be appended to the commit.
> Once done, this is extremely difficult to reverse. As such, it is highly recommended to
> use the no-reply email address provided by GitHub for your account.
>
> You can retrieve this email by navigating to your [Email settings](https://github.com/settings/emails) and checking the
> "Keep my email address private" checkbox.
> It's also recommended to keep the "Block command line pushes the expose my email" box checked.
>
> <details>
> <summary mmary>Screenshot on the "Email settings" page, with the "Keep my email address private" checkbox checked.</summary>
>
> ![Screenshot on the "Email settings" page, with the "Keep my email address private" checkbox checked.](https://github.com/flerouwu/Bismuth/assets/67294530/7a9b5e4f-ef0f-4e7a-b5f7-0ac36e6e370e)
>
> </details>
<br />

1. On your new fork, navigate to the `src/main/resources/resources/lang` directory.

      <details>
        <summary>Screenshot of the language file directory.</summary>

   ![Screenshot of the language file directory.](https://github.com/flerouwu/Bismuth/assets/67294530/baffc2c1-d3f6-4f22-aef6-2871cb6cd191)

      </details>
   <br />

2. On the top-right of the page, click the "Add file" dropdown, and select "Create new file".

   <details>
   <summary>Screenshot of the "Create new file" button.</summary>

   ![Screenshot of the "Create new file" button.](https://github.com/flerouwu/Bismuth/assets/67294530/3375d482-7a0b-4077-bf06-2c9cc9ca42f6)

</details>
<br />

3.  Insert `{TRANSLATION_TAG}/info.toml` as the file name. The path should update to include your translation tag once
    you press `/`.

       <details>
       <summary>Screenshot of the file path, along with the translation tag and `info.toml`.</summary>

    ![Screenshot of the file path, along with the translation tag and `info.toml`.](https://github.com/flerouwu/Bismuth/assets/67294530/3fd2b859-a3b1-44e6-b4d5-1e3cf92fcc81)

       </details>

       <br />

4.  Input your `info.toml` information. If you have already done this locally, you can copy-paste.

       <details>
       <summary>Screenshot of an `info.toml` file content.</summary>

       ![Screenshot of an `info.toml` file content.](https://github.com/flerouwu/Bismuth/assets/67294530/ddbe5eab-8518-4317-b52d-8f00f2f3cc38)

       </details>
       <br />

5.  Click "Commit changes...". This will add the `info.toml` file into your fork of Bismuth.
    For the commit message, you should use `i18n(TAG): add {LANGUAGE} info` (e.g. `i18n(en_AU): add English (Australia) info`).
    Finally, click "Commit changes" once more.

> [!CAUTION]
> If you do not wish to have your email address publicly visible, confirm that you have done the above changes
> from the last caution warning. Once done, you should confirm that the "Commit Email" dropdown has the no reply
> email selected. It will be in the format of `0000000+username@users.noreply.github.com`.

   <details>
   <summary>Screenshot of the "Commit changes" modal with a meaningful commit message.</summary>

![Screenshot of the "Commit changes" modal with a meaningful commit message.](https://github.com/flerouwu/Bismuth/assets/67294530/b5be45e6-d718-4544-8b16-a9c46afc5dbd)

   </details>
<br />

6.  Once you have commited the `info.toml` file, you can now use the "Upload files" feature to upload the remaining
    translation files. You should now be in the `src/main/resources/lang/{TAG}/` directory. Return to the "Add file" dropdown
    and select the "Upload files" action.

    <details>
    <summary>Screenshot of the "Upload files" button.</summary>

    ![Screenshot of the "Upload files" button.](https://github.com/flerouwu/Bismuth/assets/67294530/1854e19d-53bb-4c27-8fe8-aa52d9ea197b)

    </details>

    <br />

7.  Drag and drop (or click the "choose your files" link) to add the remaining files. The files should begin uploading.

       <details>
       <summary>Screnshot of the "Upload files" page with files uploading.</summary>

    ![Screnshot of the "Upload files" page with files uploading.](https://github.com/flerouwu/Bismuth/assets/67294530/aa443ffb-fdb0-498b-816a-23987dd71cb6)

       </details>
    <br />

8.  After verifying that the files uploaded successfully, it's time to commit your changes. Make sure to add a meaningful commit
    message, like the below example in the screenshot (`i18n(en_AU): add English(Australia) translations`). Once done, click the
    "Commit changes" button.

    <details>
    <summary>Screenshot of the "Commit changes" form with a meaningful commit message.</summary>

    ![Screenshot of the "Commit changes" form with a meaningful commit message.](https://github.com/flerouwu/Bismuth/assets/67294530/af860cf2-d784-47d8-99c5-19fee85932d4)

    </details>

    <br />

#### Finally, creating a Pull Request

Pull Requests in GitHub allows other users to request changes to the main repository. You can read more about them [here](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests).

Make sure you have your fork of the project ready, and have added your translations. For a guide on how to do this, follow the above steps.

Time to create a pull request:

1.  On your fork, navigate to the main repo home by clicking `Bismuth` in the top-left corner of the page.
    You should see the orange box with the text "main had recent pushes x minutes ago" or similar.

    <details>
    <summary>Screenshot of your fork's repository home page.</summary>

    ![Screenshot of your fork's repository home page.](https://github.com/flerouwu/Bismuth/assets/67294530/51db3123-29c7-4441-8960-c16ce4eec1cd)

    </details>

    <br />

2.  Click the green "Compare & pull request" button to the right of that box.

       <details>
       <summary>Screenshot of the green "Compare & pull request" button.</summary>

    ![Screenshot of the green "Compare & pull request" button.](https://github.com/flerouwu/Bismuth/assets/67294530/54f68861-8c4b-473f-8e55-4bde0f0d635c)

       </details>
    <br />

3.  Time to write the pull request! Add a meaningful title, such as "[Translations] Add English (Australia) translation".
    Optionally, write a quick summary of the changes you made. If you are creating a new translation, this can be ignored.

    Click the green "Create pull request" button.

    **Note:** the below screenshot may look a little different.

    <details>
    <summary>Screenshot of the "Create pull request" page, with sample information filled in.</summary>

    ![Screenshot of the "Create pull request" page, with sample information filled in.](https://github.com/flerouwu/Bismuth/assets/67294530/df2c4067-fe69-48b4-842c-59a8f4db1e7a)

    </details>

    <br />

4.  Keep your ears, eyes, and notifications open for a response from a repo collaborator. They may request changes (such as formatting),
    or report issues to you. Once done, your translation will be merged with the main Bismuth repository and you'll be added to the
    contributors list. :tada:
