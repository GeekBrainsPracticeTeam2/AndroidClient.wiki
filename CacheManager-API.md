CacheManager class solves problems of updating cached dictionaries and retrieving actual data from REST-service.

v.1.0

Constractor **CacheManager cacheManager = new CacheManager(Context context);** Context is needed to create DBHelper.

Method **checkUpdates(String table)** - check, if update for table needed? As table param you should set table name from DBHelper class. It is DBHelper.TB_SITES_NAME and DBHelper.TB_PERSONS_NAMES. **Returns true or false.**

Method **updateDictionary(String table)** - retrieve and store in cache actual dictionaries. As table param you should set table name from DBHelper class. It is DBHelper.TB_SITES_NAME and DBHelper.TB_PERSONS_NAMES