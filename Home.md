### Dependencies
* Python > 3.4.0
* Selenium Python Module >= 2.53.1
* [Selenium Browser Driver](http://www.seleniumhq.org/download/) (currently BSF Auto Search supports Firefox, Chrome, and IE)
  * For best results, the Firefox browser driver is recommended. 

### Setup
1. Verify that both the Selenium Browser Driver and Python are installed.
2. Install the Selenium Python Module using PIP:
  ```
pip install -r REQUIREMENTS
```
3. Add your settings to the included ‘settings.ini’.
4. Add your search data to the included ‘search.txt’ (one entry per line).
5. Run the script:
  ```
python bsfas.py
```