นาย ภูริศ สืบจิต 683450190-5

classDiagram
    class Colorable {
        <<interface>>
        +howToColor() void
    }

    class GeometricObject {
        <<abstract>>
        -String color
        -boolean filled
        -Date dateCreated
        #GeometricObject()
        #GeometricObject(String color, boolean filled)
        +getColor() String
        +setColor(String color) void
        +isFilled() boolean
        +setFilled(boolean filled) void
        +getDateCreated() Date
        +toString() String
        +getArea()* double
        +getPerimeter()* double
    }

    class Triangle {
        -double side1
        -double side2
        -double side3
        +Triangle()
        +Triangle(double side1, double side2, double side3)
        +Triangle(double side1, double side2, double side3, String color, boolean filled)
        +getSide1() double
        +getSide2() double
        +getSide3() double
        +getArea() double
        +getPerimeter() double
        +toString() String
    }

    class Square {
        -double side
        +Square()
        +Square(double side)
        +Square(double side, String color, boolean filled)
        +getSide() double
        +setSide(double side) void
        +getArea() double
        +getPerimeter() double
        +howToColor() void
        +toString() String
    }

    GeometricObject <|-- Triangle : extends
    GeometricObject <|-- Square : extends
    Colorable <|.. Square : implements

