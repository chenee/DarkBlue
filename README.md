仿照LightBlue的central模式实现全部功能，升级logger机制，可以在线查看BT log状态(直接使用NSLog())。
并且可以随时mail当前log给需要的人。希望这个框架可以方便您的蓝牙的开发和调试。

LightBlue(https://itunes.apple.com/cn/app/lightblue-bluetooth-low-energy/id557428110?mt=8
) like Bluetooth LE demo ,with full function of central mode.

improve the debug logger ,you can lookup the log at run time without connect to Xcode
you even could send the logger direct to other developer with email(e.g tester send log to developer),
by your iphone.it's pretty cool.  wish it could help you for your BT LE development.

## Writing a single-byte command (issue #2)

When a command is a single byte (e.g. 0x26 to trigger a temperature read),
declare the buffer as `uint8_t`, NOT `uint16_t`. A `uint16_t` array holds
two bytes per element, so `sizeof(bytes)` returns 2 and the peripheral
receives `0x26 0x00` instead of the expected single byte `0x26`, which is
why the write appears to succeed but no result is ever read back.

```objc
const uint8_t bytes[] = {0x26};   // one byte, not uint16_t
NSData *data = [NSData dataWithBytes:bytes length:sizeof(bytes)];

[LGUtils writeData:data
       charactUUID:@"<characteristic-uuid>"
       serviceUUID:@"<service-uuid>"
        peripheral:peripheral
        completion:^(NSError *error) {
            // Read the result only AFTER the write completes;
            // do not fire the read in parallel with the write.
            [LGUtils readDataFromCharactUUID:@"<characteristic-uuid>"
                             serviceUUID:@"<service-uuid>"
                              peripheral:peripheral
                              completion:^(NSData *data, NSError *error) {
                NSLog(@"Data : %s Error : %@", (char *)[data bytes], error);
            }];
        }];
```

BTW:
logger howto ,please refer to :http://code4app.com/ios/524b9f5b6803faf178000000
or refer the "F**King Source Code :)"

the last and most important thing is : I'm still working on it ,so feel free to touch me
chenee543216@gmail.com



