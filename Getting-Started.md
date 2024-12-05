# Getting Started:
Here we will run through creating the full MVC for your feature/module you would like to build. Each, let's call them feature(s) will have three categories of files:
- Model
- Views
- Controller

The `Model` is what communicates with the database, the `View` is what you see as a user and the `Controller` connects the two.

In the project directory, the files are located as follows:
```
├───app
│   ├───config
│   ├───controllers
│   ├───helpers
│   ├───libraries
│   ├───models
│   └───views
│       ├───includes
│       ├───items
│       ├───lists
│       └───pages
├───DB
└───public
    ├───ajax
    ├───css
    └───js
```

Depending on if a feature requires to work with multiple tables that are connect to one another we will generally have one file in the `controllers` folder for it and one file in the `models` view for it, Where as with the `views` we will has a subfolder named after our feature/model and within that subfolder we will have +- 3 files, each file for one of the CRUD operations, for example:

Let's say you want to add a feature called **Lists**, where a user can create lists and then assign items to a specific list.

We need to create the following:
- Model
- Controller
- View
- Add a way for the user to access the feature.

# Step 1 - Create Model:
In your `app/models` directory create a new file called 'ListsModel.php' and add the following code to it:
```php
class ListsModel {
    private $db;
    
    public function __construct(){
      $this->db = new Database;
    }
}
```

# Step 2 - Create Controller:
In your `app/controllers` directory create a new file called 'Lists.php' and we can then add some basic code to it:
```php
class Lists extends Controller{
    public function __construct(){
      // Load Models
     /*
      *  NB - It is important that the model name you pass here is
      * spelt the same as your model file name.
     */
      $this->listModel = $this->model("ListsModel"); 
    }

    // Load All Posts
    public function index(){      
      $this->view("lists/index", []);
    }

    public function add(){      
      // Used when creating a new list
    }

    public function edit($id){
      // Used when editing a specific list
    }

    public function delete($id){
      // Used when deleting a specific list
    }
}
```
# Step 3 - Create Views:
We need to add three views:
- Adding
- Updating
- Viewing

In your `app/views` directory, create a sub directory and call it `lists`, then add 3 files:
- add.php
- edit.php
- index.php

below are the boiler plate code for each file:
## add.php
```html
<?php require APPROOT . '/views/includes/header.php'; ?>
<a href="<?php echo URLROOT; ?>" class="btn btn-light"><i class="fa fa-backward" aria-hidden="true"></i> Back</a>
      <div class="card card-body bg-light mt-5">
        <h2>Add List</h2>
        <p>Add a list to group your items</p>
        <form action="<?php echo URLROOT; ?>/lists/add" method="post">
          <div class="form-group">
              <label>List Name:<sup>*</sup></label>
              <input type="text" name="name" class="form-control form-control-lg <?php echo (!empty($data['list_err'])) ? 'is-invalid' : ''; ?>" value="<?php echo $data['name']; ?>" placeholder="Add a list...">
              <span class="invalid-feedback"><?php echo $data['list_err']; ?></span>
          </div>    
          <div class="form-group">
              <label>Description:<sup>*</sup></label>
              <input type="number" name="description" class="form-control form-control-lg <?php echo (!empty($data['description_err'])) ? 'is-invalid' : ''; ?>" value="<?php echo $data['description']; ?>" placeholder="Add a description...">
              <span class="invalid-feedback"><?php echo $data['description_err']; ?></span>
          </div>
          <input type="submit" class="btn btn-success" value="Submit">
        </form>
      </div>
<?php require APPROOT . '/views/includes/footer.php'; ?>

```