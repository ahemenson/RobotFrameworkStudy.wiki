### Baixar os arquivos (ChromeDriver e GeckoDriver)
  https://www.seleniumhq.org/download/

### Tornar os arquivos executáveis e mover para a pasta /usr/local/share
  chmod +x ~/Downloads/chromedriver
  sudo mv -f ~/Downloads/chromedriver /usr/local/share/chromedriver

  chmod +x ~/Downloads/geckodriver
  sudo mv -f ~/Downloads/geckodriver /usr/local/share/geckodriver

### Criar os links simbólicos
  sudo ln -s /usr/local/share/chromedriver /usr/local/bin/chromedriver
  sudo ln -s /usr/local/share/chromedriver /usr/bin/chromedriver

  sudo ln -s /usr/local/share/geckodriver /usr/local/bin/geckodriver
  sudo ln -s /usr/local/share/geckodriver /usr/bin/geckodriver







