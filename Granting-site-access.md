When a registered user requests access to sites, the admin gets an email with links like http://rc-predict-dev.partners.org/idgen/sites/ME
to visit and add the user by email. This can be tedious when several sites are requested. A Python+MongoDB hack to grant access is given below:

* Log in to MongoDB:

```js
mongo mongodb://admin:password@localhost:27017/idgen
```

* Find out the user's request list:

```js
> use idgen
> db.users.find()
```

It should be something like `"requestedSites" : [ "AD", "AM", "BM"]`

* Launch Ipython and generate JSON access list for that user:

```python
import pandas as pd
df= pd.DataFrame(columns=[])
df["siteId"]= requestedSites
df["siteRole"]= "member"
df.to_json('idgen-access.json', orient='records')
```

* Update the access list at MongoDB with contents of `idgen-access.json`:

```js
> db.users.replaceOne({ "_id" : ObjectId("6156105630bd08e9630274bf")}, { ..., "access" : [{"siteId":"AD","siteRole":"member"},{"siteId":"AM","siteRole":"member"},{"siteId":"BM","siteRole":"member"}], ... })
```

