# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

# Changed

## [1.0.42] - 2026-04-17
- Captions in webviews/dialogs are now h1 elements instead of label elements [DF-6025].
- Added pbAlwaysShowConfigureButton to cWebWidget and cWebWidgetContainer to allow showing configuration options even when the container is not in edit mode [DF-6030].
- Fix MultiSelectList not selecting the proper row when clicking the checkbox after a FindFromBottom [DF-5653].
- Marked functions private to cleanup the class reference [DF-5999].
- Fixed Flat_Touch theme refering to --warningRegular when it should have been --df-WarningRegular instead [DF-5482].
- Prevent Weblist/Webgrid from sending OnFocus to the server if pbEnabled is set to false [DF-5955].
- Avoid sending empty responses in error situations during call handling. Always try to generate a response with error messages. [DF-5939]
- Fixed WebDD_Debug.wo giving errors in problem resolution panel due to missing use statement [DF-5901].
- Add property (pbSizeToCurrentCard) for cWebCardContainer and cWebTabContainer to change height based on the currently active card/tab [DF-5907].
- Changed piDefaultRowHeight to psDefaultRowHeight so that it is more consistent with psDefaultColumnWidth [DF-5930].

## [1.0.41] - 2026-03-10

- New icons for packages.

## [1.0.40] - 2026-03-05

- Added WebListView, WebListModel, WebListFooterView, WebListController, WebListPagedModel, WebListPlaceHolderView to the javascript df namespace object [DF-5867].
- Fixed a bug in df.sys.string.copyCase which was causing issues when using mmmm within psMask with peDataType typeDate / typeDateTime [DF-5851].

## [1.0.39] - 2026-02-07

- Initial version as a package.