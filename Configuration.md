# LandLord Configuration & Translations

**Note: please copy lines between ``# BEGIN`` and ``# END`` markers, the rest is only template to help you locating lines and sections!**

## Implementing Custom Flags
Choose a custom **StateFlag** _(true/false, allow/deny)_ from the WorldGuard wiki _([WorldGuard flags](https://worldguard.enginehub.org/en/latest/regions/flags/))_, from your own or from another plugin. Memorize its id named ``flag_id``.

- Stop your server and open ``Landlord/config.yml``. Then check out this section and add the ``flag_id`` to the list.
  ```yml
  Flags:
    ...

    # BEGIN
    - 'flag_id'
    # END

    ...
  ```
- Go down a few lines and add this section, replacing the ``flag_id``, the material and the expected default values.
  ```yml
  Manage:
    commands:
      ...

    # BEGIN
    flag_id:
      enable: true
      item: REDSTONE
      default:
        friends: true
        everyone: false
    # END

    spread-flags:
      ...
  ```
- Save & open your language file, like ``Landlord/messages/en.yml``. Then check out this section and replace the ``flag_id`` and the expected title and description.\
  **WARNING: First letter uppercase is necessary!**
  ```yml
  ...
  Commands:
    ...
    Manage:
      ...
      invalidArguments: ...

      # BEGIN
      AllowFlag-id:
        title: '&cAllow something'
        description:
          - ' &7Toggle the ability for someone to'
          - ' &7do something'
      # END

    Help:
      ...
  ```
- Save & restart.
- Don't forget to add the required permission to players that should be able to configure the new flag: ``landlord.player.manage.flag-id``
- Enjoy your new flag in-game!

## Translations
Feel free to translate the plugin in the way that suits you best, to use the translations provided and to suggest improvements by making a pull request _([Make a Pull Request](https://github.com/LandlordPlugin/LandLord/pulls))_.

You can view, copy and modify everything from this page: _[Translations](https://github.com/LandlordPlugin/LandLord/tree/development/LandLord-core/src/main/resources/messages)_.

- In order to use the provided translations, stop your server and open ``Landlord/config.yml``. Then check out this line and replace the value with your language ``id``.
  ```yml
  ...

  # BEGIN
  language: ``id``
  # END

  ...
  ```
- Save & restart.