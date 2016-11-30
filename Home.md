## Welcome to the AFAmazonS3Manager wiki!
  
```
//
//  ViewController.m
//  tests3
//
//  Created by milano fili on 11/29/16.
//  Copyright © 2016 milano fili. All rights reserved.
//

#import "ViewController.h"

#import "AFAmazonS3Manager/AFAmazonS3RequestSerializer.h"
#import "AFAmazonS3Manager/AFAmazonS3ResponseSerializer.h"
#import "AFNetworking/AFHTTPSessionManager.h"
#import "UIActivityIndicatorView+AFNetworking.h"

static NSString * const kSampleS3URL = @"/1B1AB822316E11E6AD840617C1CD8F11/aa3e397c-8874-4232-9760-ac6944be77df-680ce6d3:15549fefb24:-7ffd";
static NSString * const kSampleS3Key = @"AKIAJHEBJEBL5KTYDD3Q";
static NSString * const kSampleS3Secret = @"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";

@interface ViewController ()

@property (nonatomic) AFAmazonS3RequestSerializer *serializer;
@property (nonatomic) AFHTTPSessionManager *manager;

@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    // Do any additional setup after loading the view, typically from a nib.
    _serializer = [AFAmazonS3RequestSerializer serializer];
    [_serializer setAccessKeyID:kSampleS3Key secret:kSampleS3Secret];
    _serializer.region = AFAmazonS3EUWest1Region;
    _serializer.bucket = @"mp-pm-resources";
    _manager = [[AFHTTPSessionManager alloc] initWithBaseURL:_serializer.endpointURL];
    _manager.requestSerializer = _serializer;
    _manager.responseSerializer = [AFHTTPResponseSerializer serializer];
    NSURLSessionTask *task = [_manager GET:kSampleS3URL parameters:nil progress:^(NSProgress *downloadProgress) {
        NSLog(@"progress : %f", downloadProgress.fractionCompleted);
        dispatch_async(dispatch_get_main_queue(), ^{
            
        });
    } success:^(NSURLSessionDataTask *task, id responseObject) {
        NSLog(@"download succeed");
        UIImage *image = [UIImage imageWithData:responseObject];
        _imageView.image = image;
    } failure:^(NSURLSessionDataTask *task, NSError *error) {
        NSLog(@"download failed due to [%@]", error.localizedDescription);
    }];
    [_indicatorView setAnimatingWithStateOfTask:task];
    [task resume];
}

- (void)didReceiveMemoryWarning {
    [super didReceiveMemoryWarning];
    // Dispose of any resources that can be recreated.
}

@end
```