05-manual-folder-order: Ручной порядок папок

AI-assisted техническая карточка для личного разбора CoMaps. Не готовый текст PR.

Проблема и результат
iOS показывает существующие режимы ядра: дата, имя, ручной порядок. Ручная перестановка
сохраняется в bm.json; новые пустые папки сначала получают сохранённый файл. Меню удерживает ID
папки при перестановке списка.

Границы
Автотесты переставляют datasource и осматривают UIKit; физический drag ими не
проверяется. Пользователь подтвердил drag и сохранение после перезапуска Mac Lab.
В самостоятельном срезе нет облачных или incoming-bridge изменений; KVS относится к теме07.

Кандидат на 14 декабря 2026 в GitHub main
База CoMaps 0d4b44b42568a6335f1879aec3a03d4e19a3e2e0
Патч proposals/saved-items/folder-order.patch
SHA-256 338f1373f3f0f42f873da00b103f5f40ed399912e2ef297ad9b980b65e5b6b2a

Управление уже существующим порядком папок через Edit и Done. Для быстрого
возврата к автоматическому порядку доступны имя и дата изменения.
В девяти файлах сохранены новые диалоги AlertPresenter из CoMaps. При ошибке
первой записи папки ядро возвращает ей прежнее состояние. Общая запись KML
осталась прежней. Поиск, сортировка содержимого и обмен через iCloud вынесены
в другие темы.

Локально проверены применение и обратимость патча, хеши исходников, синтаксис
Swift и структура проекта Xcode. Для этой версии запланированы 3 теста ядра,
10 XCTest и сборка Release без подписи. Результаты предыдущей версии приведены ниже.

Ручная проверка на iPhone перед отправкой
1. На чистых тестовых данных создать две пустые папки. Проверить доступность Edit.
2. Через Edit перетащить вторую папку вверх, нажать Done и полностью перезапустить
   приложение. Проверить порядок и наличие обеих папок.
3. Вернуть сортировку по имени, затем по дате изменения. Проверить, что действия
   меню по-прежнему относятся к выбранной папке. Снять интерфейс до и после.

Предыдущая версия от 1 декабря
База CoMaps c868fa733bd77a99cb3b72659ac90cbaa3214b65, коммит fork
4197f857b00ad240181d2cff67740c3af49ada1d. Ветка содержит десять файлов
исходников и тестов. Edit обновляется сразу, когда на экране создают вторую
папку или удаляют одну из двух. Это покрывает новый, десятый XCTest.
https://codeberg.org/pvl-grdv/comaps-contrib/commit/4197f857b00ad240181d2cff67740c3af49ada1d
Прежний SHA-256
e9d3385f99f641fa0b5f706ed95e80e1e828fdccb603880d1b2e3d5e6336d429.
Все 3 native-теста и 10 XCTest прошли на этой базе без ошибок, пропусков и
ожидаемых падений. Собран неподписанный Release для iPhoneOS. Точный отчёт:
../../evidence/folder-order-46501121573.json.
https://github.com/pvl-grdv/comaps-icloud-ci/actions/runs/46501121573

Предыдущая независимая проверка от 12 ноября
SHA-256: 6fd4191c2d0fe4a3b47be123c8ae081019ecf7314de4e7065deec428761e3727
База: 871febfffe0ef2a970d4f6973442dd80c632da01
Проверенный CI: https://github.com/pvl-grdv/comaps-icloud-ci/actions/runs/43176499388
Точный проверенный коммит: de8b66286684b9e884bfb75babe15721a13ffaac
PASS: native=3, XCTest=9,0 ошибок/пропусков/expected failures,
unsigned Release archive. Проверены реальные методы, журналы и SHA артефактов.
Доказательство: ../../evidence/folder-order-43176499388.json.
Общий отчёт: ../../evidence/saved-items-43176499388.txt.
Ни одна тема не опубликована в CoMaps.

Зависимости
Патч применяется отдельно к указанной базе CoMaps.

Регрессии общего набора
Bookmarks_ManualFolderOrderPersistsEmptyCategories
Bookmarks_NewCategorySaveFailureRestoresUnsavedState
BookmarkFolderOrderTests.testManualOrderMovesNewEmptyCategories
BookmarkFolderOrderTests.testAutomaticModeRejectsMoves
BookmarkFolderOrderTests.testInvalidDestinationsLeaveOrderUntouched
BookmarkFolderOrderTests.testUnknownCategoryLeavesOrderUntouched
BookmarkFolderOrderTests.testNewFolderIsAppendedToExistingManualOrder
BookmarkFolderOrderTests.testAutomaticSortRestoresCategoryNameOrder
BookmarkFolderOrderTests.testSynchronizationEndedNotificationClosesFolderEditingUI
BookmarkFolderOrderTests.testMenuTargetRemainsSameCategoryAfterRemoteOrderChanges
BookmarkFolderOrderTests.testRemovedMenuTargetNoLongerResolvesToAnotherCategory
HostedBookmarksUISmokeTests.testHostedLibraryOrderingAndSearchScreens
Точные source paths, границы с соседними темами и список файлов: ../../plan.json.
Полный текущий план166 XCTest и Local167 не означают, что каждый из8 срезов проверен самостоятельно.

Происхождение кода/идей
{
  "kind": "existing CoMaps core exposed and extended on iOS"
}

Связанные запросы CoMaps (состояния — ../../README.txt)
https://codeberg.org/comaps/comaps/pulls/4377
https://codeberg.org/comaps/comaps/issues/4881

Исторические патчи (НЕ порядок применения)
https://github.com/pvl-grdv/comaps-icloud-ci/blob/2d3c2da80f1e4c3a850d8820c68311952744bbe4/patches/ios-folder-order.patch
https://github.com/pvl-grdv/comaps-icloud-ci/blob/2d3c2da80f1e4c3a850d8820c68311952744bbe4/patches/hosted-bookmarks-ui-smoke.patch
https://github.com/pvl-grdv/comaps-icloud-ci/blob/2d3c2da80f1e4c3a850d8820c68311952744bbe4/patches/show-reorder-controls.patch
https://github.com/pvl-grdv/comaps-icloud-ci/blob/2d3c2da80f1e4c3a850d8820c68311952744bbe4/patches/folder-order-lifecycle.patch
https://github.com/pvl-grdv/comaps-icloud-ci/blob/2d3c2da80f1e4c3a850d8820c68311952744bbe4/patches/stable-category-menu-target.patch
https://github.com/pvl-grdv/comaps-icloud-ci/blob/2d3c2da80f1e4c3a850d8820c68311952744bbe4/patches/hosted-ui-window-lifecycle.patch

В общем наборе десять XCTest этого класса, один входящий/cloud тест принадлежит
теме 08. В самостоятельном срезе на 871febff было девять методов. На c868fa73
добавилась отдельная проверка кнопки Edit. KVS относится к теме 07.

Исторический CI39580010991 был успешным на базе a644; он сохранён как история
и не подменяет новую независимую проверку CI43176499388 на базе871febff.
