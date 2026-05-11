# 1. Общие соображения

Начиная с версии 1.9.2 проект переходит на [формат текстур KTX](https://www.khronos.org/ktx/). Для всех трехмерных моделей, используемых для подвижного состава и для объектов маршрутов необходимо преобразование исходных растровых текстур (PNG, JPG, BMP, TGA, etc) в формат KTX.

Все 3D-модели, поставляемые с [официальной сборкой симулятора](https://www.rusrailsim.ru/download-rrs/), а так же [официальные дополнения](https://www.rusrailsim.ru/dlc/), уже содержат преобразованные текстуры и в дополнительной обработке не нуждаются.

Все вновь разрабатываемые дополнения необходимо подвергать преобразованию перед их передачей конечному пользователю. Для этого в комплект поставки игры входит инструментарий [ktxTools](https://github.com/maisvendoo/RRS/tree/v1.10.0-devel/tools/texture-compressor).

# 2. Преобразование текстур модели

Запускаем инструмент `bin/ktxTools.exe`. Для сжатия текстур одной модели открываем вкладку "Сжатие текстур модели". 

<p align="center">
<img width="740" height="569" alt="image" src="https://github.com/user-attachments/assets/a215b7ec-0d4e-4858-9a35-9ccf00195e48" />
</p>

Открываем файл модели кнопкой `Открыть`, выбирая в появившемся диалоге файл с расширением `*.gltf`
<p align="center">
<img width="699" height="449" alt="image" src="https://github.com/user-attachments/assets/e4303ce6-ae1f-42ed-a8e2-b64f2a68367d" />
</p>

<p align="center">
<img width="699" height="449" alt="image" src="https://github.com/user-attachments/assets/e4303ce6-ae1f-42ed-a8e2-b64f2a68367d" />
</p>

