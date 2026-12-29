# Skin FedoraFrVector

[![Tests](https://github.com/Fedora-Fr/mw-fedora-fr-skin/actions/workflows/devops.yml/badge.svg)](https://github.com/Fedora-Fr/mw-fedora-fr-skin/actions/workflows/devops.yml)

This MediaWiki skin is based on Vector.

## Installation

```php
// Default skin: you can change the default skin. Use the internal symbolic
// names, ie 'vector', 'monobook':
wfLoadSkin( 'FedoraFrVector' );
$wgDefaultSkin = 'vector-2022';
$wgVectorUseIconWatch = true;
$wgVectorResponsive = true;
// Night mode
$wgVectorNightMode['beta']            = true;
$wgVectorNightMode['logged_out']      = true;
$wgVectorNightMode['logged_in']       = true;
$wgDefaultUserOptions['vector-theme'] = 'os';
// Example: Collapse all menus
$wgDefaultUserOptions['vector-main-menu-pinned'] = 1;
$wgDefaultUserOptions['vector-page-tools-pinned'] = 1;
$wgDefaultUserOptions['vector-toc-pinned'] = 1;
$wgDefaultUserOptions['vector-appearance-pinned'] = 1;
```
