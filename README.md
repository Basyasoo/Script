@echo off
chcp 65001 > nul
title Установка ПО для ВсОШ (ИИ)

echo === [1/4] Подготовка папки и скачивание дистрибутивов ===
mkdir "%TEMP%\VSOSH" 2>nul
cd /d "%TEMP%\VSOSH"
if errorlevel 1 goto :ERROR

echo Скачивание Python 3.10.11...
curl -f -L -o python310.exe "https://www.python.org/ftp/python/3.10.11/python-3.10.11-amd64.exe"
if errorlevel 1 (
    echo [ОШИБКА] Не удалось скачать Python 3.10.11. Проверьте интернет или доступ к python.org.
    goto :ERROR
)

echo Скачивание Visual Studio Code...
curl -f -L -o vscode.exe "https://code.visualstudio.com/sha/download?build=stable&os=win32-x64-user"
if errorlevel 1 (
    echo [ОШИБКА] Не удалось скачать Visual Studio Code.
    goto :ERROR
)

echo Скачивание LibreOffice...
curl -f -L -o libreoffice.msi "https://download.documentfoundation.org/libreoffice/stable/24.8.4/win/x86_64/LibreOffice_24.8.4_Win_x86-64.msi"
if errorlevel 1 (
    echo [ОШИБКА] Не удалось скачать LibreOffice. Возможно, версия на сервере обновилась.
    goto :ERROR
)

echo.
echo === [2/4] Тихая установка программ (подождите, окна скрыты) ===
echo Установка Python 3.10...
start /wait "" python310.exe /quiet InstallAllUsers=1 PrependPath=1 Include_test=0
if errorlevel 1 (
    echo [ОШИБКА] Сбой при установке Python 3.10. Убедитесь, что скрипт запущен от имени администратора.
    goto :ERROR
)

echo Установка VS Code...
start /wait "" vscode.exe /VERYSILENT /NORESTART /MERGETASKS=!runcode,addcontextmenufiles,addcontextmenufolders,associatewithfiles,addtopath
if errorlevel 1 (
    echo [ОШИБКА] Сбой при установке VS Code.
    goto :ERROR
)

echo Установка LibreOffice...
start /wait "" msiexec.exe /i libreoffice.msi /qn /norestart
if errorlevel 1 (
    echo [ОШИБКА] Сбой при установке LibreOffice.
    goto :ERROR
)

echo.
echo === [3/4] Установка библиотек Python ===
set "PY_BIN=C:\Program Files\Python310\python.exe"
if not exist "%PY_BIN%" (
    echo [ОШИБКА] Не найден установленный Python по пути: %PY_BIN%
    goto :ERROR
)

"%PY_BIN%" -m pip install --upgrade pip
"%PY_BIN%" -m pip install numpy pandas scikit-learn matplotlib seaborn tqdm catboost xgboost lightgbm ipykernel
if errorlevel 1 (
    echo [ОШИБКА] Не удалось установить одну или несколько библиотек Python.
    goto :ERROR
)

echo.
echo === [4/4] Установка расширений VS Code ===
set "CODE_BIN=%LOCALAPPDATA%\Programs\Microsoft VS Code\bin\code.cmd"
if not exist "%CODE_BIN%" (
    echo [ОШИБКА] Не найден исполняемый файл VS Code по пути: %CODE_BIN%
    goto :ERROR
)

for %%E in (
    ms-python.python
    ms-python.vscode-pylance
    KevinRose.vsc-python-indent
    ms-toolsai.jupyter
    ms-toolsai.jupyter-keymap
    ms-toolsai.jupyter-renderers
    ms-toolsai.vscode-jupyter-slideshow
    ms-toolsai.vscode-jupyter-cell-tags
    MS-CEINTL.vscode-language-pack-ru
    ms-vscode.hexeditor
) do (
    echo Установка расширения: %%E
    call "%CODE_BIN%" --install-extension %%E --force
    if errorlevel 1 (
        echo [ОШИБКА] Не удалось установить расширение %%E
        goto :ERROR
    )
)

echo.
echo === ПРОВЕРКА УСТАНОВКИ ===
"%PY_BIN%" --version
"%PY_BIN%" -c "import numpy, pandas, sklearn, matplotlib, seaborn, tqdm; print('Блок 1 библиотек: OK')"
if errorlevel 1 goto :ERROR
"%PY_BIN%" -c "import catboost, xgboost, lightgbm, ipykernel; print('Блок 2 библиотек: OK')"
if errorlevel 1 goto :ERROR

echo.
echo ========================================================
echo УСТАНОВКА УСПЕШНО ЗАВЕРШЕНА!
echo ========================================================
pause
exit /b 0

:ERROR
echo.
echo ========================================================
echo ВЫПОЛНЕНИЕ ПРЕРВАНО ИЗ-ЗА ОШИБКИ (см. сообщение выше).
echo Окно не закрыто специально, чтобы вы могли прочитать причину.
echo ========================================================
pause
exit /b 1
