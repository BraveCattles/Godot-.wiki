![Image](https://github.com/BraveCattles/Godot-/blob/main/Image/photo.png)

LineEdit2获取Control的节点的方法：   (获取父节点的子节点的属性)
var no :Control =get_node("../../../Node2D/Control")

Node2D获取Button的节点的方法：   (获取子节点的属性)
var no:Button =get_node("Node2D2/Node2D5/Button")

Button获取Node2D的节点的方法：   (获取父节点的属性)
var no:Node2D=get_node("../../..")

LineEdit2获取LineEdit1的节点的方法：    (获取同类节点的属性)
var no:LineEdit=get_node("../LineEdit1")