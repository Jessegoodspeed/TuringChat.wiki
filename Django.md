# Django Notes

### Sending JSON as response in view.py
* https://stackoverflow.com/questions/9262278/django-view-returning-json-without-using-template

```python

from django.http import HttpResponse
import json

def [function](request):

	some_json = {
		'var1': 'foo',
		'var2': 'bar',
	}

	data = json.dumps(some_json)

	return HttpResponse(data, content_type='application/json')
	

```