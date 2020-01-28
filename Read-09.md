## Route parameters
**Are named URL segments that are used to capture the values specified at their position in the URL. The captured values are populated in the req.params object, with the name of the route parameter specified in the path as their respective keys.**
_To define routes with route parameters, simply specify the route parameters in the path of the route._
_Since the hyphen (-) and the dot (.) are interpreted literally, they can be used along with route parameters for useful purposes._
_To have more control over the exact string that can be matched by a route parameter, you can append a regular expression in parentheses (())_

## Subdocuments
**Are documents embedded in other documents. In Mongoose, this means you can nest schemas in other schemas. Mongoose has two distinct notions of subdocuments: arrays of subdocuments and single nested subdocuments.**
_Subdocuments are similar to normal documents. Nested schemas can have middleware, custom validation logic, virtuals, and any other feature top-level schemas can use. The major difference is that subdocuments are not saved individually, they are saved whenever their top-level parent document is saved._
**Subdocuments have save and validate middleware just like top-level documents. Calling `save()` on the parent document triggers the `save()` middleware for all its subdocuments, and the same for `validate()` middleware.**

