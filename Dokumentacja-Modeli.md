# Material Model

_let Material = new Schema({<br>_
  _material_code: {type: String},<br>_
  _material_category: {type: String},<br>_
  _material_unitPrice: {type: Number},<br>_
  _material_isAvalible: {type: Boolean},<br>_
  _material_height: {type: Number},<br>_
  _material_view: {type: String}_});<br>

# Todo Model

_let Todo = new Schema({<br>_
  _todo_description: {type: String},<br>_
  _todo_responsible: {type: String},<br>_
  _todo_priority: {type: String},<br>_
  _todo_completed: {type: Boolean}});<br>_

# Summary Model
_let summary = new Schema({<br>_
    _date: {type: Date, default: Date.now},<br>_
    _user: {type: String, default: "Unknown"},<br>_
    _name: {type: String},<br>_
    _email: {type: String},<br>_
    _basket: {type: JSON}  <br>_

# User Model
_let UserSchema = new Schema({<br>_
  _name: {type: String},<br>_
  _email: {type: String},<br>_
  _password: {type: String},<br>_
  _date: {type: Date,<br>_
  _default: Date.now},<br>_
  _companyName: {type: String,},<br>_
  _address: {type: String},<br>_
  _city: {type: String},<br>_
  _zipCode: {type: String},<br>_
  _nipCode: {type: String},<br>_
  _cart: {type: JSON}<br>_


