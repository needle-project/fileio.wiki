#1. Instalation
## 1.1 Using composer 
Create/add to composer.json
```
{
  "require": {
    "needle-project/fileio": "dev-master"
  },
  "repositories": [
    {
      "type": "vcs",
      "url": "https://github.com/needle-project/fileio"
    }
  ]
}
```
Afterwards run `composer install` or `composer update` depending on the context.
## 1.2. Cloning repository using git
```
git clone https://github.com/needle-project/fileio.git
```
Run `composer install` in the library path.

#2. Usage
```

``