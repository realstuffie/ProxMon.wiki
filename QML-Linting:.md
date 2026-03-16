# QML Linting

## Setup

Install Qt6 lint tools:
```bash
# Debian/Ubuntu
apt install qt6-declarative-dev-tools

# Fedora
dnf install qt6-qtdeclarative-devel

# openSUSE
zypper install qt6-declarative-devel
```

Verify:
```bash
qmllint --version
```

Must succeed and must not reference `/usr/lib/qt5/bin/qmllint`.

## VS Code configuration

In `.vscode/settings.json`:
```json
"qml.lint.enabled": true,
"-I", "/usr/lib/x86_64-linux-gnu/qt6/qml"
```

## If QtQuick still fails after fixing qmllint

Build the project first so generated QML metadata exists, then set import paths if needed:
```bash
export QML2_IMPORT_PATH=/usr/lib/x86_64-linux-gnu/qt6/qml:$PWD/contents/qml:$PWD/contents/lib
export QML_IMPORT_PATH=/usr/lib/x86_64-linux-gnu/qt6/qml:$PWD/contents/qml:$PWD/contents/lib
```

## Health check
```bash
which qmllint; qmllint --version 2>&1; ls -d /usr/lib/*/qt6/qml 2>/dev/null
```