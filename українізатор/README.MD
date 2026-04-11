# Українізатор Divinity Original Sin 2 Definitive Edition
Українська неофіційна локалізація гри Divinity Original Sin 2 by Larian Studios


## Про локалізацію
Це неофіційний переклад з англійського оригінального тексту. Переклад здійснюється вручну, без автоматичного машинного перекладу. Автори: lora8124, Val-El, Entouche, erulairy.


### Вміст
Цей пакунок містить:
- README.MD - із вказівками до встановлення українізатора
- language.lsx - модифікований файл визначення мови для гри
- Тека Ukrainian, яка містить мовні файли у форматі .xlm
- Тека Public, яка містить альтернативне тло завантаження.


## Встановлення
1. Встановлюється супер просто на англійську версію.
2. Спочатку зробіть бекап:
   - Відкрийте теку з локалізацією гри, вона знаходиться десь тут:
     - ..\Divinity Original Sin 2\DefEd\Data\Localization
       - **Для Steam:**
         - ..\SteamLibrary\steamapps\common\Divinity Original Sin 2\DefEd\Data\Localization
   - Тут знайдіть файл language.lsx і перейменуйте на language_backup.lsx
3. Завантажте файл [divinity-os2-ukr-2.2.zip](https://github.com/OrchidSoleil/ukr-divinity-original-sin-2/releases/download/divinity-os2-ukr-2.2/divinity-os2-ukr-2.2.zip) 
   - Розпакуйте його з заміною у теку ..\Divinity Original Sin 2\DefEd
     - Якщо питатиме, чи замінювати файли - погоджуйтесь.  
4. Все! Можна запускати гру і насолоджуватися фортом Радість.


## Оновлення
1. Завантажте нову версію файлу divinity-os2-ukr.zip 
   - Розпакуйте його з заміною в ігрову теку: ..\Divinity Original Sin 2\DefEd
     - **Для Steam:**
       - \SteamLibrary\steamapps\common\Divinity Original Sin 2\DefEd
   - Якщо питатиме, чи замінювати файли - погоджуйтеся.  
4. Все! Запускайте гру і насолоджуйтеся.


## Відкат
1. Відкрийте теку з локалізацією гри, вона знаходиться десь тут:
     - ..\Divinity Original Sin 2\DefEd\Data\Localization
2. Тут знайдіть папку Ukrainian та файл language.lsx
     - Видаліть їх.
3. Тут знайдіть файл language_backup.lsx і перейменуйте на language.lsx
4. З теки Public видаліть теку Game. Не хвилюйтеся, там лише адаптований екран завантаження.
5. Все! Ви повернули оригінальну мову.