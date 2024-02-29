Welcome to the Godot- wiki!
extends Node2D

var mySprite = null

func _ready():
    # 获取子节点的属性
    mySprite = $Sprite
    print(mySprite.position)  # 打印子节点的位置

    # 获取父节点的属性
    var parent = self.get_parent()
    print(parent.position)  # 打印父节点的位置

    # 获取同级节点的属性
    var sibling = get_node("..").get_node("SiblingNode")
    print(sibling.position)  # 打印同级节点的位置

