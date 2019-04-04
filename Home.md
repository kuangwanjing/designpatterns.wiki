Welcome to the designpatterns wiki!
## Adapter:
### json adapter with Go json package

Sometimes, we get a json back from the HTTP response and may need to convert some data fields into other data structure. Copying the common fields and converting the target fields is a quick and easy way to achieve that goal. However, copying leads to human mistake and code duplication. We can customize our version of "unmarshal" and marshal and let them do the conversion. On the other hand, we may get an array of similar objects in a json array. We can think about it as all the objects are "inherited" from one base class and have their own attributes. In this case, we can use twice json parsing to extract the "type" of objects and use that "type" to decode corresponding attributes. One of the applications is dealing with data with different version.

3 techniques are used:

1. Customize the encoding and decoding on a single field to fix data structures discrepancy. See json_adapter/src/json/tech1.go for more details.

2. Use double unmarshal to decode a list of similar objects. See json_adpater/src/json/tech2.go for more details.

3. Improved version of double unmarshal. See json_adapter/src/json/tech3.go for more details.  