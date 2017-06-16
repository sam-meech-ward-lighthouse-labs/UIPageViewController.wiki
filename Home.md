# UIPageViewController
 
## Create a Page View Controller
 
* Create a new iOS Project.
* In the storyboard, delete the initial view controller and drag a new UIPageViewController on to the storyboard. Set this view controller is the initial view controller.
![Imgur](http://i.imgur.com/IMQLXrj.png)
* Delete the `ViewController.m` and `ViewController.h` and create a new `UIPageViewController` file.
![Imgur](http://i.imgur.com/FmxGj3o.png)
* Connect the new page view controller code file to the page view controller in the storyboard.
![Imgur](http://i.imgur.com/h1J3xV5.png)
 
### Add a view controller for the individual pages
* Create a new view controller file for the single page. Name this view controller `SinglePageViewController`.
* Drag a new view controller onto the storyboard and connect it to the single page view controller file you just created.
![Imgur](http://i.imgur.com/5eqTAw8.png)
* Create a new label on this view controller and connect it via an IBOutlet to the view controller's `.m` file to keep it private. We will use this label to display the current page number.
* We usually connect view controllers using segues so that they can be accessed by other view controller. We're going to do things a little differently right now, instead of connecting this view controller using a segue, we're going to give it an identifier so that we can access it through code.
* Give your single page view controller a storyboard id.
![Imgur](http://i.imgur.com/GSVHxUn.png)
* Before we create a new instance of this view controller, we need a way to update the label to show the current page number. Since the label is a private property we need to add a public property to the single page view controller so that the page number can be set by the page view controller:
 
```objective-c
@property (nonatomic, assign) int pageNumber;
```
 
* Then in the single page view controller `viewDidLoad` method, set the label's text to be the page number.
 
```objective-c
- (void)viewDidLoad {
    [super viewDidLoad];
    // Do any additional setup after loading the view.
    
    self.label.text = [NSString stringWithFormat:@"Page: %i", self.pageNumber];
}
```
 
* Now let's add an initial page to the page view controller, this is what the user will see when the view controller loads before they start interacting with it. Add the following code to the page view controller's `viewDidLoad`
 
```objective-c
- (void)viewDidLoad {
    [super viewDidLoad];
    // Do any additional setup after loading the view.
    
    SinglePageViewController *viewController = [self.storyboard instantiateViewControllerWithIdentifier:@"single-page-view-controller"]; // 1
    
    viewController.pageNumber = 1; // 2
    
    [self setViewControllers:@[viewController] direction:UIPageViewControllerNavigationDirectionForward animated:NO completion:nil]; // 3
}
```
 
1. Create a new instance of the `SinglePageViewController` from the storyboard using it's storyboard identifier.
2. Set the view controller's page number using the page number int property.
3. Set the initial view controllers for the page view controller. Since we are only showing a single page at a time, we will only pass in a single view controller here. When we use this method to set the initial view controllers, we don't want any animations so we set animated to NO. And since the direction only matters when animated is set to YES, we don't have to worry about this right now.
 
* If you run the app right now you should be able to see the first page on the view controller.
![Imgur](http://i.imgur.com/VNTTh3X.png)
 
## Add more pages
 
* Let's add some more pages to our page view controller.
* In order to add more pages to the page view controller, we need to implement the `UIPageViewControllerDataSource`. So instead of just passing all of the view controllers in at once, we wait for the page view controller to ask for a new view controller, then hand it over using the data source.
* Make sure that your page view controller conforms to the `UIPageViewControllerDataSource` then in the `viewDidLoad` set the page view controller's data source to `self`
 
```objective-c
- (void)viewDidLoad {
    [super viewDidLoad];
    // Do any additional setup after loading the view.
    
    self.dataSource = self;
```
 
* Now add the page view controller data source methods to the view controller
 
```objective-c
- (UIViewController *)pageViewController:(UIPageViewController *)pageViewController viewControllerAfterViewController:(UIViewController *)viewController {
    
    int previousPageNumber = ((SinglePageViewController *)viewController).pageNumber; // 1
    
    SinglePageViewController *nextPageViewController = [self.storyboard instantiateViewControllerWithIdentifier:@"single-page-view-controller"]; // 2
    
    nextPageViewController.pageNumber = previousPageNumber+1; // 3
    
    return nextPageViewController; // 4
}
 
- (UIViewController *)pageViewController:(UIPageViewController *)pageViewController viewControllerBeforeViewController:(UIViewController *)viewController {
    
    int previousPageNumber = ((SinglePageViewController *)viewController).pageNumber; // 1
    
    SinglePageViewController *nextPageViewController = [self.storyboard instantiateViewControllerWithIdentifier:@"single-page-view-controller"]; // 2
    
    nextPageViewController.pageNumber = previousPageNumber-1; // 3
    
    return nextPageViewController; // 4
}
```
 
1. Get the previous view controller's page number. Since the view controller that we are currently looking at gets passed into this method, we can access it's properties before creating the next view controller. In this case we can get the last view controller's page number. Because these methods pass us a generic `UIViewController`, we need to cast it to our custom `SinglePageViewController`.
2. Create a new instance of the `SinglePageViewController` from the storyboard using it's storyboard identifier.
3. Set this new view controller page number to be either one more, or one less than the previous view controller's, depending on if we're going forwards or backwards.
4. Return the view controller so that the page view controller can use it.
 
## Limit the number of pages
 
* Instead of just paging through an endless number of pages, try to limit the number of pages to just 5.
 
## Add images to the pages
 
* Add a `UIImageView` to the single page view controller.
* Use an array of images to control the number of pages that we can see and add each image to the view controller.
 
## Change to scrolling instead of page curl.
 
* Right now we're using the default page curl which makes it look like were swiping through pages in a book. Change this to a scrolling gesture like we have in `UIScrollView`. You can do this in the storyboard or programmatically.