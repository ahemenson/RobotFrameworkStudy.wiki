### Baixar os arquivos (ChromeDriver e GeckoDriver)

* https://www.seleniumhq.org/download/

### Extrair os arquivos na pasta Downloads

* unzip chromedriver_linux64.zip
* tar -xvzf geckodriver*

### Tornar os arquivos executáveis na pasta Downloads

* chmod +x chromedriver
* chmod +x geckodriver

### Mover os arquivos para o diretório /usr/local/share

* sudo mv -f chromedriver /usr/local/share/chromedriver
* sudo mv -f geckodriver /usr/local/share/geckodriver
  
### Criar os links simbólicos

* sudo ln -s /usr/local/share/chromedriver /usr/local/bin/chromedriver
* sudo ln -s /usr/local/share/chromedriver /usr/bin/chromedriver

* sudo ln -s /usr/local/share/geckodriver  /usr/local/bin/geckodriver
* sudo ln -s /usr/local/share/geckodriver  /usr/bin/geckodriver









