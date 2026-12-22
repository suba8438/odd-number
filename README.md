@echo off
echo Odd Numbers from 1 to 100:
for /L %%i in (1,2,100) do (
    echo %%i
)
echo BUILD SUCCESS
exit /b 0
