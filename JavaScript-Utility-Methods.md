# 1. parseJSON()
Parse JSON string or throw an error.
```javascript
function parseJSON(data) {
	data = data || "";
	try {
		return JSON.parse(data);
	} catch (error) {
		throw new Error({
			type: 'JSON.parse',
			message: error.stack,
			reason: error.message
		});
	}
}
```
# 2. toJSON()
Safely parse JSON strings (no errors).
```javascript
function toJSON(data) {
	data = data || "";
	try {
		return JSON.parse(data);
	} catch (error) {
		return {
			type: 'JSON.parse',
			message: error.stack,
			reason: error.message
		};
	}
}
```

