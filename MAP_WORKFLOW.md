# Рабочие репозитории карт

Инструкция пользователя: каждый завершённый проход коммитить локально, затем
отправлять свежие коммиты и основного репозитория, и Cells в удалённые origin.
Проверять SHA удалённой ветки; не считать запуск push доказательством завершения.

- Исходники: обычный Git в корне `KnoxMap-dev`.
- Скомпилированные ячейки: отдельный `cells-local.git`, рабочее дерево `dist`.
- Редактор/ручные рецепты: соседний `../PZMapStudio` со своим Git.

Обычная отправка после завершения первичной загрузки:

```bash
git push origin master
git --git-dir=cells-local.git --work-tree=dist push origin master
git --git-dir=cells-local.git --work-tree=dist ls-remote --heads origin master
```

Cells origin:
https://github.com/j0schihatake/KnoxMap_Omsk_Novosibirsk_Moskwa_Krasnodar_Cells_ProjectZomboid

Первичную большую историю отправлять последовательными fast-forward порциями,
с проверкой принятого коммита после каждой. Не использовать force push и не
переписывать локальную историю ради загрузки. Незакоммиченные изменения другого
агента не включать. Публикацию в Steam Workshop пользователь делает сам.
