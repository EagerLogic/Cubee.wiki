# Properties

Cubee uses a JavaFX like property API to implement databinding and animations. In Cubee almost every properties of a component is implemented with properties. You can set or get a value of a property, you can bind a property to an another property or expression, or you can listen to it's changes.

## Getting a property's value
You can easily get the actual value of a property using it's get() method. Forexample if you want to read a labels actual text, you can simply type:

    String actualText = label.textProperty().get();

## Setting a property's value
Setting a property's value is as easy as getting it. To change a labels font size you can simply type:

    label.fontSizeProperty().set(24);

## Listening for changes
You can add change listeners for a property. In this case, the change listener's onChanged() method is called every time when the value of the property is changed. Something like this:

    label.boundsWidthProperty().addChangeListener(new IChangeListener {
    
        @Override
        public void onChanged(Object sender) {
            // TODO do something with the new value
            System.out.println(label.boundsWidthProperty().get());
        }
    }); 

# Data Binding
The biggest advantage of using the Property API is that you can bind properties and expressions to eachother.

## Simple binding
For a simple example lets create a panel which width is always follows an another panel's width. For this we simply type:

    myPanel.widthProperty().bind(otherPanel.boundsWidthProperty());

Any time when otherPanel's width is changed by any reason, myPanel width will changed too.

## Expression Binding
The simple binding is very usefull in a lot of cases but there are many situations when it's just isn't enough. For example if we want to calculate the panels size based on more than one value.

To show you how to use Expressions, let's assume that we want to create a panel, which is a rectangle, so it's width and height are the same, and this width and height is always equals with an another panels longer edge. In this case you can use the following code.

    // bind the width of the panel to an expression which calculates it's size
    rectPanel.widthProperty().bind(new AExpression<Integer>() {
    
        {
            // list the properties which changes fires this expression
            this.bind(otherPanel.boundsWidthProperty(), otherPanel.boundsHeightProperty());
        }
    
        @Override
        public Integer calculate() {
            // calculate the new width of the panel
            if (otherPanel.boundsWidthProperty.get() > otherPanel.boundsHeightProperty().get()) {
                return otherPanel.boundsWidthProperty();
            } else {
                return otherPanel.boundsHeightProperty().get();
            }
        }
    
    });  
     
    // bind the height of the panel to the width of the panel to be always equal
    rectPanel.heightProperty().bind(rectPanel.widthProperty());

## Bidirectional bind
There are some situations when you want to synchronize 2 property which can be changed.
You can use bidirectional bind for this. 

Using bidirectional bind allows you to bind 2 property the way that any of them can be changed from outside, and it's change is reflected to the another property.

For example, if you want to create two textbox, and you want that if you type in any of that, than the other textbox's text will follow it's changes, than you can use bidirectional bind like this:

    RootPanel.get().getElement().appendChild(CubeePanel.getInstance().getElement());

    VBox root = new VBox();
    CubeePanel.getInstance().setRootComponent(root);

    TextBox tb1 = new TextBox();
    root.getChildren().add(tb1);

    TextBox tb2 = new TextBox();
    root.getChildren().add(tb2);

    tb1.textProperty().bidirectionalBind(tb2.textProperty());

