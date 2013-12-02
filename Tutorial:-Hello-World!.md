In this tutorial we are creating a very simple Cubee UI which is the well-known Hello World!

First of all, we need to create a CubeePanel instance, and place it in the DOM. The CubeePanel is basically a div element which allways fills the entire browser.

After that we need to create a Label component and set it's textProperty to "Hello Cubee!".

And finally we need to set this label as the root component of the CubeePanel.

The following code can be goes in the GWT EntryPoint's onModuleLoad() method.


    public void onModuleLoad() {
        // adding cubee panel to the root
        RootPanel.get().getElement().appendChild(CubeePanel.getInstance().getElement());
		
        // creating a label
        Label lblHello = new Label();
        lblHello.textProperty().set("Hello Cubee!");
		
        // adding label as the child of the CubeePanel
        CubeePanel.getInstance().setRootComponent(lblHello);
    }

