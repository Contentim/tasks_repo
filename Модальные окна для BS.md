---
tags:
  - websoft
  - важное
---
## Окно с кнопками Удалить-Отменить - имеется step
```
RESULT = {

    command: "confirm",
    title: (ArrayCount(get_objects_id()) > 1 ? i18n.t("do_you_want_delete_file_sources") : i18n.t("do_you_want_delete_file_source")),
    confirm_result:
    {
        command: "eval",
        form_fields: [{
            'name': 'step',
            'value': 'remove_confirm'
        }]
    },
    acceptLabel: StrI18N('GLOBAL/ra_delete'),
    rejectLabel: StrI18N('GLOBAL/ra_cancel'),
    type: 'destructive'
};
```