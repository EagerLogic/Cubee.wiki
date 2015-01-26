In this tutorial we are creating a very simple Cubee UI which is the well-known Hello World!

First of all we need to create our HTML page which contains the DIV element for Cubee.

    <!DOCTYPE html>
    <html style="width: 100%; height: 100%; margin: 0px; padding: 0px;">
        <head>
            <script type="text/javascript"  src="/HelloCubee/HelloCubee.nocache.js"></script>
        </head>
        <body style="width: 100%; height: 100%; margin: 0px; padding: 0px;">
            <iframe src="javascript:''" id="__gwt_historyFrame" style="width:0;height:0;border:0;display:none"></iframe>

		<!-- Cubee will render in this container -->
		<div id="main-container" style="width: 100%; height: 100%;"></div>
        </body>
    </html>

Next we need to create a CubeePanel instance which is associated with the "main-container" div. The CubeePanel instance will be the root of all the Cubee components. We can do it in the MainEntryPoint's onModuleLoad() method.

    public class MainEntryPoint implements EntryPoint {

	@Override
	public void onModuleLoad() {
		DivElement divElement = (DivElement.as(RootPanel.get("main-container").getElement()));
		CubeePanel cp = new CubeePanel(divElement);

		Panel root = new Panel();
		root.widthProperty().bind(cp.clientWidthProperty());
		root.heightProperty().bind(cp.clientHeightProperty());
		cp.setRootComponent(root);

		Label lbl = new Label();
		lbl.textProperty().set("Hello!!!");
		root.getChildren().add(lbl);
	}

    }

