## Async DB with Promises

##### JavaScript
```javascript
db.get('Meghan').then(
    function (info) {
        return info.age;
    }
).catch(
    function (err) {
        console.error(err);
    }
);
```

```javascript
db.get('Meghan').then(function (info) { return info.age; }).catch(function (err) { console.error(err); });
```

##### Vessel
```javascript
db get 'Meghan' then {
	..age
} catch {
	console log ..
}
```

```javascript
db get 'Meghan' then { ..age } catch { console log .. }
```


