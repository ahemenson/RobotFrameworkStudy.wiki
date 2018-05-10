### Baixar os arquivos (ChromeDriver e GeckoDriver)
  https://www.seleniumhq.org/download/

### Tornar os arquivos executáveis

chmod +x ~/Downloads/chromedriver

### Mover os arquivos para o diretório /usr/local/share
  sudo mv -f ~/Downloads/chromedriver /usr/local/share/chromedriver
  
### Criar os links simbólicos
  sudo ln -s /usr/local/share/chromedriver /usr/local/bin/chromedriver
  sudo ln -s /usr/local/share/chromedriver /usr/bin/chromedriver






