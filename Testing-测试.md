# 测试驱动


#端到端测试VS单元测试


#测试工具
##Jasmine
##Karma

#写单元测试


#Angular单元测试框架

#配置测试环境

#测试Service和HTTP


##HTTP的考虑
在Angular中，Service以一个单纯的类开始它的生命周期，
##Stubs

##Mocks

##Http模拟后端

##addProviders钩子
一开始测试Angular代码的时候，有一件事情是比较复杂的，那就是我们会需要做许多手动的依赖注入。
当测试Angular代码的时候，我们不得不手动设置注入，这很不错，因为它给了我们更多的控制权。
因此，当我们测试Http请求的时候，我们并不会真的想去注入一个真的Http类，但是我们想注入一个看起来像Http的，可以接收请求并返回我们需要的内容。

为了达到这样的目的，我们创建了一个使用模拟后端的Http类。

我们在beforeEach这个钩子里使用addProviders，这个钩子会调用一个回调函数，使得在每次测试前，beforeEach中的内容都会被执行，这就给了我们一个机会来配置真实Http的替代类。

code/routes/music/test/services/SpotifyService.spec.ts
```
describe('SpotifyService', () => {
  beforeEach(() => {
    addProviders([
      BaseRequestOptions,
      MockBackend,
      SpotifyService,
      provide(Http, {
        useFactory: (backend: ConnectionBackend,
                     defaultOptions: BaseRequestOptions) => {
        return new Http(backend, defaultOptions);
      }, deps: [MockBackend, BaseRequestOptions]}),
    ]);
  });
```

注意到addProviders的参数是一个我们将会用到的providers的数组。

BaseRequestOptions和SpotifyService是那些类的继承，但是最后一个provider有一点复杂：

code/routes/music/test/services/SpotifyService.spec.ts

```
provide(Http, {
        useFactory: (backend: ConnectionBackend,
                     defaultOptions: BaseRequestOptions) => {
        return new Http(backend, defaultOptions);
      }, deps: [MockBackend, BaseRequestOptions]}),
```
这段代码使用provide，以工厂模式创建了一个Http类（useFactory那个关键词就是这个作用）

这个工厂的签名中显示需要一个ConnectionBackend和一个BaseRequestOption实例。deps后面是这个类的依赖[MockBackend，BaseRequestOptions]，这和useFactory中的两个参数是意义对应的。

最后，我们要返回自定的Http类，作为这个函数的返回值。

我们得到了什么好处？接下来我们测试的时候，当我们代码需要Http的注入时，实际注入的都将会是我们自定义的Http实例。

这是一个非常棒的思路：使用以来注入来定制依赖并且将我们要测试的功能隔离开来。

##测试getTrack
现在，当我们为这个服务写测试的时候，我们需要确认我们访问的是正确的URL

>Note：如果你没有看过Routing章节的music样例，你可以在这里找到样例代码//TO DO：添加到routing的链接

让我们开始为getTrack方法写测试

code/routes/music/app/ts/services/SpotifyService.ts

```
getTrack(id: string): Observable<any[]> {
   return this.query(`/tracks/${id}`);
}
```
如果你记得这个功能是如何工作的，它使用了query方法，根据传入的参数来创建URL。

code/routes/music/app/ts/services/SpotifyService.ts
```
query(URL: string, params?: Array<string>): Observable<any[]> {
   let queryURL: string = `${SpotifyService.BASE_URL}${URL}`;
   if (params) {
      queryURL = `${queryURL}?${params.join('&')}`;
   }
   return this.http.request(queryURL).map((res: any) => res.json());
}
```
我们传入/tracks/${id}来调用getTrack('TRACK_ID')，实际的URL应该是https://api.spotify.com/v1/tracks/TRACJ_ID。

下面是我们写的测试代码：
```
describe('getTrack', () => {
    it('retrieves using the track ID',
      inject([SpotifyService, MockBackend], fakeAsync((svc, backend) => {
        var res;
        expectURL(backend, 'https://api.spotify.com/v1/tracks/TRACK_ID');
        svc.getTrack('TRACK_ID').subscribe((_res) => {
          res = _res;
        });
        tick();
        expect(res.name).toBe('felipe');
      }))
    );
  });
```
这看起来有点多，我们将它分解来看。
每次我们要用的依赖的写测试的时候，我们都要通过Angular的injector来提供需要的类的实例。我们使用：
```
intject([Class1,...ClassN],(instance1,...instanceN)=>{
   ...testing code...
})
```
当你测试的代码返回的是一个Promise或者是一个RxJS的Obervable对象时，你可以使用fakeAsync助手来测试这些代码以检查是否是同步的。通过这种方式，你调用tick()函数之后，每一个Promises都会被完成，每一个Obervable都会被通知。
代码如下：
```
inject([SpotifyService, MockBackend], fakeAsync((spotifyService, mockBackend) =>\{  
   ...
}));
```






#测试组件的路由



