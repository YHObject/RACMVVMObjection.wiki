1.项目初始化配置
+(void)load{
    [JSObjection setDefaultInjector:[JSObjection createInjector:[[AppModule alloc]init]]];
}

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // Override point for customization after application launch.
    
    self.services = [self yh_getObjection:@protocol(YHViewModelServicesProtocol)];
    self.navigationControllerStack = [[YHNavigationControllerStack alloc] initWithServices:self.services];
    [self.services resetRootTo:Router_Weather];
    
    self.window.backgroundColor = [UIColor whiteColor];
    [self.window makeKeyAndVisible];
    
    return YES;
}