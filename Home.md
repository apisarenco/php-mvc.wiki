PhpMVC is not just another MVC framework. It is built for people that come from ASP.NET MVC and want to use a similar set of principles to quickly build web applications in PHP, without having a steep learning curve.

***
**Current project state: early Alpha. Usage is encouraged for enthusiasts, but know that you'll probably need to add fixes to the framework itself.**
***

## Features of PhpMVC include:
* Shared views
* Partial views
* Master layout view
* View sections
* Composing models from POST data to pass to controller action
* ViewBag object in addition to the model
* Autoloader, tuned to include any PHP class source file on request, if it matches the naming conventions

## Features to be developed:
* Routing (controlled from the controller, similar to attributes in ASP.NET MVC, also controlled from RouteConfig)
* Inversion of Control, application level: Initialize constructors by injecting needed objects, and get rid of static fields in Application class.
* Bundles (CSS, JS), with compression
* More template engines support
* Integration with composer
* Area support (similar to ASP.NET MVC)
* Better authorization support, easily configured
* More support for extensions, by providing a better, Event Driven Architecture.
* Inversion of Control, framework level: Create separate controller+action resolved and View resolver, that can be dynamically replaced by extensions or mock objects
* Web API clone. Dynamically select serialization format, make it possible to pass queries, Web API format, into SQL.

# Quick Start guide
## Requirements
PhpMVC requires PHP 5.5 or later. Further enhancements 
Download the whole package. It contains 3 directories and a .htaccess file. If you're using anything but Apache, make sure to translate these simple rules.
The directories can be placed in the document root, or deeper into the directory tree in the directory root. It should automatically detect its location, and adjust URLs and include paths accordingly.

The 3 directories are:
* PhpMvc - contains the framework itself. Inside you will find the Modules directory, which will be used for extensions.
* Content - static content - CSS, JS, images. Currently it contains Bootstrap, for demo purposes.
* App - this is your web application. The directories Controllers and Views are required, and are automatically used by the framework, with that exact structure. The rest of the directories you are free to create, delete, modify as you see fit. Right now, as you download, you will get a very simple demo application with 1 controller.

### Adding a controller
Create a class source file in the App/Controllers directory, <ControllerName>.class.php. The class must extend \PhpMvc\Core\Controller class. If that controller will use views, you will need to add the <ControllerName> directory into App/Views directory.
Sample code (from the included demo):
    `<?php`
    `//File Name: App/Controllers/Home.class.php`
    `namespace App\Controllers;`
    `use App\Models\Home\IndexVM;`
    `class Home extends \PhpMvc\Core\Controller {`
    `}`

### Adding an action
Create a public method called <Action>. The default action is Index, unless specified differently in Routes.
`
    <?php
    namespace App\Controllers;
    use App\Models\Home\IndexVM;
    class Home extends \PhpMvc\Core\Controller {
    	public function Index() {
    	}
    }
`
You can also specify for which HTTP Verb the action should apply. The above example works for all HTTP verbs. To make the action respond only to a specific HTTP verb, prepend the verb to the action name, using PascalCase. The example below will have a new action method, that would fire on all POST requests for that action.
`
    <?php
    namespace App\Controllers;
    use App\Models\Home\IndexVM;
    class Home extends \PhpMvc\Core\Controller {
    	public function Index() {
    	}
    	public function PostIndex() {
    	}
    }
`
To output a view, simply return the result of the call to the method View(). The view will automatically be selected from the /App/Views directory, searching in either /App/Views/<ControllerName>/<ActionName>.php, or /App/Views/_shared/<ActionName>.php. It is also supports the same naming convention as the Action methods, being able to prepend the HTTP Verb to the view name. You can also pass a model object as a parameter. That object will be available as the variable $model in the view.
`
    <?php
    namespace App\Controllers;
    use App\Models\Home\IndexVM;
    class Home extends \PhpMvc\Core\Controller {
    	public function Index() {
    		return $this->View();
    	}
    }
`
To pass data to the action, simply include it as parameters to the action. They will be populated from the URL when you provide more than the controller and action in it. They will also be populated from POST data, if the keys in the POST data coincide with the parameter names. If an action parameter has a defined type, then it will be inferred that it's the view model type, so an object of that type will automatically be created, its fields will be populated with data from POST (names matching), and that object will be sent as an argument to the Action.
`
    <?php
    namespace App\Controllers;
    use App\Models\Home\IndexVM;
    use PhpMvc\Core\Application;
    class Home extends \PhpMvc\Core\Controller {
    	public function GetIndex() {
    		$model = new IndexVM();
    		$model->name = Application::$Session->name;
    		return $this->View($model);
    	}
    	public function PostIndex(IndexVM $model) {
    		Application::$Session->name = $model->name;
    		Application::Redirect('~/Home/Index');
    	}
    }
`
The above example also illustrates automated session handling and redirects.

As you can see, the URL in the Redirect call has a tilde. The Tilde stands for Application Root, and is replaced with the URL to the application root. The second parameter it takes is the HTTP code for redirect.

### Views
The architecture of Master page (Layout) and Page (View) is maintained as it is in ASP.NET MVC. A view may have a master layout, which is like a skeleton for the entire view collection (website design). A layout view defines the page markup, including <html> tag, <head>, <body> and everything else that's common across all pages having this master layout. A layout can define named sections, where content will be placed from other views. It also defines the main section, which has a short hand method, Page().
`
    <?php use PhpMvc\Core\Application; use PhpMvc\View; ?>
    <!DOCTYPE html>
    <html>
    <head>
    	<?php View::Section("head"); ?>
    </head>
    <body>
    	<!-- Some content -->
    	<?php View::Page(); ?>
    	<!-- Some content -->
    	<?php View::Section("tail"); ?>
    </body>
    </html>
`
To use this layout in views, and insert content in those sections, the following example shows how to do it:
`
    <?php use PhpMvc\View; View::Layout("__layout.php");?>
    Hello World!
    <?php View::StartSection("head") ?>
    <!-- stuff that goes into the head tag of __layout.php -->
    <?php View::EndSection(); ?>
`
As you can see, it's not required to use every section. The content that's not in any section will be inserted by the View::Page() call in the layout.