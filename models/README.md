# Модели ЛТМ и МПСА для Protégé

[Открыть страницу с кнопками «Скопировать»](https://rustamsadriev.github.io/ltm-mpsa-registry/models/)

## Русские подписи в Protégé

Если в ЛТМ видны названия вида `class_objects_pump`, закройте модель, замените [Registry.owl](https://raw.githubusercontent.com/RustamSadriev/ltm-mpsa-registry/main/models/set-2/Registry.owl) из комплекта №2 и заново откройте `LTM.owl`. Выберите **View → Render by rdfs:label**. При стандартных языковых настройках Protégé дополнительных действий не требуется.

В этом выпуске у импортированных сущностей появились русские подписи без языкового тега. Собственные сущности отображаются жирным, импортированные — обычным шрифтом. [Посмотреть «Оповещатель» в ветви ЛТМ](https://rustamsadriev.github.io/ltm-mpsa-registry/#ltm-annunciator).

## Код моделей без архива

Нажмите на имя файла для просмотра полного текста. Сохраняйте его в кодировке UTF-8 под исходным именем. У каждого комплекта своя папка.

| Комплект | Текст файлов |
|---|---|
| №1 | [LTM.owl](https://raw.githubusercontent.com/RustamSadriev/ltm-mpsa-registry/main/models/set-1/LTM.owl) · [MPSA.owl](https://raw.githubusercontent.com/RustamSadriev/ltm-mpsa-registry/main/models/set-1/MPSA.owl) |
| №2 | [LTM.owl](https://raw.githubusercontent.com/RustamSadriev/ltm-mpsa-registry/main/models/set-2/LTM.owl) · [MPSA.owl](https://raw.githubusercontent.com/RustamSadriev/ltm-mpsa-registry/main/models/set-2/MPSA.owl) · [Registry.owl](https://raw.githubusercontent.com/RustamSadriev/ltm-mpsa-registry/main/models/set-2/Registry.owl) · [catalog-v001.xml](https://raw.githubusercontent.com/RustamSadriev/ltm-mpsa-registry/main/models/set-2/catalog-v001.xml) |
| №2 для прежних маппингов | [LTM.owl](https://raw.githubusercontent.com/RustamSadriev/ltm-mpsa-registry/main/models/set-2/mapping-compat/LTM.owl) · [MPSA.owl](https://raw.githubusercontent.com/RustamSadriev/ltm-mpsa-registry/main/models/set-2/mapping-compat/MPSA.owl) · [catalog-v001.xml](https://raw.githubusercontent.com/RustamSadriev/ltm-mpsa-registry/main/models/set-2/mapping-compat/catalog-v001.xml) |

## Архивы и просмотр моделей

| Скачать ZIP | Состав | Посмотреть в браузере |
|---|---|---|
| [Комплект №1](https://raw.githubusercontent.com/RustamSadriev/ltm-mpsa-registry/main/models/set-1.zip) | Самостоятельные модели ЛТМ и МПСА | [Открыть](https://rustamsadriev.github.io/ltm-mpsa-registry/standalone.html#ltm-roles) |
| [Комплект №2](https://raw.githubusercontent.com/RustamSadriev/ltm-mpsa-registry/main/models/set-2.zip) | ЛТМ и МПСА с импортом общего реестра | [Открыть](https://rustamsadriev.github.io/ltm-mpsa-registry/#ltm-roles) |

Распакуйте каждый архив целиком в отдельную папку. В Protégé выберите **File → Open** и откройте `LTM.owl` или `MPSA.owl` из основной папки комплекта. Во втором комплекте оставьте `Registry.owl` и `catalog-v001.xml` рядом с моделями. Чтобы посмотреть общий реестр отдельно, откройте `Registry.owl`.

В обоих комплектах у ЛТМ 48 проектных ролей в 17 группах. Откройте `LTM.owl` и перейдите в **Entities → Object properties → Связь [ЛТМ] → Выполняет роль [ЛТМ]**. Знак вопроса отмечает роли для обсуждения.

В каждом архиве есть инструкция «Как открыть.txt». [Контрольные суммы SHA-256](SHA256SUMS) позволяют проверить целостность скачанных архивов.
