Layout components can be used to place and position components on the screen. Cubee contains the most basic layout components.

All the layouts in Cubee extends the ALayout abstract class.

# Panel

The Panel layout component is the most basic layout component. It can contain several components and other layouts of course. These childern components can overlap each other. You can use the child components' translateX and translateY property to set the position of the component inside the panel. The translateX and translateY properties defines the horizontal and vertical distance of the child components top-left corner, form the parent panel's top-left corner in pixels.

## Width and Height

The panel component contains a width and a height property. These properties are null by default, which means, that the panels size will be the minimum which needed to show the childrens. If there isn't any children, than the panel's size will be 0x0 pixels.

You can change this properties to any non negative value. The panel clips it's content, so if you set some size for the panel, then the child which does not fit in this size, will be clipped.

## MinWidth, MinHeight, MaxWidth, MaxHeight

There are some situations when you don't want to set an exact size for the panel, but you want to limit it's minimum or maximum width or height.

The minWidth, minHeight, maxWidth, maxHeight properties can help in this situation. These properties are null by default which means that the Panel's size isn't limited at all, but you can change any of the to limit the size of the Panel.

## Example

For just a very stupid example, lets create a panel which contains two overlapping buttons.

    // creating the panel
    Panel panel = new Panel();
    panel.widthProperty().set(100);
    panel.heightProperty().set(100);
    panel.backgroundProperty().set(new ColorBackground(Color.LIGHT_GRAY));
    root.getChildren().add(panel);

    // creating the first button
    Button button1 = new Button();
    button1.textProperty().set("Button 1");
    button1.translateXProperty().set(20);
    button1.translateYProperty().set(20);
    panel.getChildren().add(button1);

    // creating the second button
    Button button2 = new Button();
    button2.textProperty().set("Button 2");
    button2.translateXProperty().set(35);
    button2.translateYProperty().set(35);
    // making the top button a bit transparent to see overlapping
    button2.alphaProperty().set(0.75);
    panel.getChildren().add(button2);

The result will looks like this:
![Cubee Panel example](http://2.bp.blogspot.com/-QBhJOtDncvM/Uzml0cKu5eI/AAAAAAAAALc/GKaHDO7pMUY/s1600/cubbee_panel_layout_example.png)


# VBox

The VBox (VerticalBox) aligns it's children vertically.
The following code show 3 buttons in a VBox:

    // creating the VBox
    VBox vbox = new VBox();
    root.getChildren().add(vbox);

    // creating the first button
    Button button1 = new Button();
    button1.textProperty().set("Button 1");
    vbox.getChildren().add(button1);

    // creating the second button
    Button button2 = new Button();
    button2.textProperty().set("Button 2");
    vbox.getChildren().add(button2);

    // creating the third button
    Button button3 = new Button();
    button3.textProperty().set("Button 2");
    vbox.getChildren().add(button3);

And the result is:
![Cubee VBox example](http://1.bp.blogspot.com/-zOdYZ48a8sY/UzmoS8nr94I/AAAAAAAAALo/e8eu21SX1Q0/s1600/cubbee_panel_layout_example.png)

## Spacing cells

You can insert empty cells if you need some space between the components. The Vbox has an addEmptyCell method and in it's parameter you can define the height of the empty cell in pixels.
This is the same as you add a null to the vbox's children and set its cell height to the desired value.

Lets insert some empty space. Now our code looks like this:

    // creating the VBox
    VBox vbox = new VBox();
    root.getChildren().add(vbox);

    // creating the first button
    Button button1 = new Button();
    button1.textProperty().set("Button 1");
    button1.widthProperty().set(100);
    vbox.getChildren().add(button1);

    // adding 10 pixels height empty cell
    vbox.addEmptyCell(10);

    // creating the second button
    Button button2 = new Button();
    button2.textProperty().set("Button 2");
    button2.widthProperty().set(150);
    vbox.getChildren().add(button2);

    // adding 15 pixels height empty cell
    vbox.addEmptyCell(10);

    // creating the third button
    Button button3 = new Button();
    button3.textProperty().set("Button 2");
    button3.widthProperty().set(200);
    vbox.getChildren().add(button3);

And the result is:
![Cubee VBox spacing example](http://3.bp.blogspot.com/-s3svmgcPnyA/UzmxbBcYB-I/AAAAAAAAAL4/VkinEdpRizg/s1600/cubbee_panel_layout_example.png)

## Align child horizontally

The VBox aligns its children to the top left by default. You can set the alignment of the individual components using the VBox's setLastCellHAlign method. Take a look at how easy it is.

    // creating the VBox
    VBox vbox = new VBox();
    root.getChildren().add(vbox);

    // creating the first button
    Button button1 = new Button();
    button1.textProperty().set("Button 1");
    button1.widthProperty().set(100);
    vbox.getChildren().add(button1);
    vbox.setLastCellHAlign(EHAlign.RIGHT);

    // adding 10 pixels height empty cell
    vbox.addEmptyCell(10);

    // creating the second button
    Button button2 = new Button();
    button2.textProperty().set("Button 2");
    button2.widthProperty().set(150);
    vbox.getChildren().add(button2);
    vbox.setLastCellHAlign(EHAlign.CENTER);

    // adding 15 pixels height empty cell
    vbox.addEmptyCell(15);

    // creating the third button
    Button button3 = new Button();
    button3.textProperty().set("Button 2");
    button3.widthProperty().set(200);
    vbox.getChildren().add(button3);
    vbox.setLastCellHAlign(EHAlign.LEFT);

And the result is:
![Cubee VBox horizontal align example](http://3.bp.blogspot.com/-IxwoeNpK-A4/UzmyvQI2LEI/AAAAAAAAAME/4dwBMpjvaZM/s1600/cubbee_panel_layout_example.png)

## Cell height and vertical align

VBox sets the height of the individual cells by the height of the child. You can change this using the VBox's setLastCellHeight() or setCellHeight() method. After this you can align the individual children vertically inside its cell using the setLastCellVAlign or setCellVAlign methods.

## The width of the VBox

By default the width of the VBox is equals the width of the widest child in it. You can override it using the VBox's width property.

# HBox

The HBox (HorizontalBox) is exectly the same like VBox just it's align its children horizotally.
