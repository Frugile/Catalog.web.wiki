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
