# Team description

### Team roles:

**Project Manager:** Raul Moldovan

**Team Lead:** Victor Andrei Florea

**Software Developer1:** Izabel Stefania Tudose

**Software Developer2:** Maria Alexandra Leoveanu

**Software Developer3:** Radu Andrei Vilnoiu

**Software Developer4:** Alexandru Iercosan-Lucaci

_Project material: https://drive.google.com/drive/u/0/folders/1JIsk79PqHp_tYbDbLfDI583MmCRasrZm_


***

### Current project:

# QResent

The purpose of ‘QResent’ is to offer teachers’ a quick, safe, customizable and easy to
 use solution for course (or any other academic activity) attendance monitoring. The application 
should be able to fully provide the benefits of physical attendance validation and even add on top 
of them as not even physical attendance is totally reliable (mistakes or intended false attendants).

Course attendants should be tracked in the time slot or when requested, by identity and 
timestamp to ensure that no future modification is made to the attendance list after the course or 
by anyone else other than the students themselves.

_Specifications 2 Nov. 2021:_
_https://docs.google.com/document/d/1Uzw17KFbn2kS2Yfr5_RLNUjy3zQGRfESBGjrvlxV4Gk/_

## System architecture

![](https://www.linkpicture.com/q/QR-arch.png)

## Technology stack

**Frameworks:**

Backend: Django
Frontend: React

**Hosting/Services:**

Authentication: 

Firebase Authentication, OAuth - Google Social Authentication


## Coding style reference:

### Django:

```python
# future
from __future__ import unicode_literals

# standard library
import json
from itertools import chain

# third-party
import bcrypt

# Django
from django.http import Http404
from django.http.response import (
    Http404, HttpResponse, HttpResponseNotAllowed, StreamingHttpResponse,
    cookie,
)

# local Django
from .models import LogEntry

# try/except
try:
    import pytz
except ImportError:
    pytz = None

CONSTANT = 'foo'


class Example(object):
    # ...
```

### React

```javascript
// bad
class extends React.Component {
  onClickDiv() {
    // do stuff
  }

  render() {
    return <div onClick={this.onClickDiv.bind(this)} />;
  }
}

// good
class extends React.Component {
  constructor(props) {
    super(props);

    this.onClickDiv = this.onClickDiv.bind(this);
  }

  onClickDiv() {
    // do stuff
  }

  render() {
    return <div onClick={this.onClickDiv} />;
  }
}

```
