Let's compare Vessel against some of the existing the options we have today.

Consider the following example where two API endpoints either add or subtract from two query parameters, a and b.

**Java / Jersey**
```java
import javax.ws.rs.*;

@GET
public class Endpoints {
    @Path("/add")
    public int sum(@QueryParam("a") int a, @QueryParam("b") int b) {
        return a + b;
    }

    @Path("/subtract")
    public int sum(@QueryParam("a") int a, @QueryParam("b") int b) {
        return a - b;
    }
}
```

**Python / Flask**
```python
from flask_restful import reqparse, Resource

parser = reqparse.RequestParser()
parser.add_argument('a', type=int)
parser.add_argument('b', type=int)

@app.route('/sum')
class AddEndpoint(Resource):
    def get(self):
        args = parser.parse_args()
        return int(args['a']) + int(args['b'])

@app.route('/subtract')
class SubtractEndpoint(Resource):
    def get(self):
        args = parser.parse_args()
        return return int(args['a']) - int(args['b'])
```

**Vessel / Jersey**
```javascript
:javax.ws.rs.*

Endpoints Get {
    MathArgs [
        a QueryParam['a'] Integer,
        b QueryParam['b'] Integer
    ]

    add Path['/add'] MathArgs {
        ..a + ..b
    }

    subtract Path['/subtract'] MathArgs {
        ..a - ..b
    }
}
```

**Or...**
```javascript
:javax.ws.rs.*

Endpoints Get {
    MathArgs [a QueryParam['a'] Integer, b QueryParam['b'] Integer]

    add Path['/add'] MathArgs { ..a + ..b }
    subtract Path['/subtract'] MathArgs { ..a - ..b }
}
```

**Or...**
```javascript
:javax.ws.rs.*, Endpoints Get { MathArgs [a QueryParam['a'] Integer, b QueryParam['b'] Integer]
add Path['/add'] MathArgs { ..a + ..b }, subtract Path['/subtract'] MathArgs { ..a - ..b } }
```

**Or...**
```javascript
:javax.ws.rs.*,Q:QueryParam,E Get{A [a Q['a']Integer,b Q['b']Integer]
add Path['/add']A{..a + ..b},subtract Path['/subtract']A{..a - ..b}}
```