This repo includes a Django application which can be used to view the Australia Stock Index and Stock price data

```bash
   cd app
   export DJANGO_SETTINGS_MODULE=asx.settings
   python manage.py migrate
   python runserver
 
```
then you open http://127.0.0.1:8000/

![asx gym index](https://github.com/guidebee/asx_gym/blob/master/docs/asx_gym_index.png "ASX GYM index")

![asx gym stock](https://github.com/guidebee/asx_gym/blob/master/docs/asx_gym_stock.png "ASX GYM stock")