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
我们有两个变量：spotifyService和mockBackend。第一个是一个SpotifyService的一个混合实例，第二个是MockBackend类的实例。注意到传入的参数（spotifyService，mockBackend）是在注入函数的第一个声明数组中规定的注入的类

//TO DO这里有点难翻译

现在我们已经设置好了注入上下文，我们可以开始写真正的测试了。我们先声明一个res变量，这个变量最终会获取到Http call的返回内容。代码如下：

```
var res
mockBackend.connections.subscribe(c=>{...});
```
这里，无论什么时候，只要模拟后端建立了新的连接，都会被通知到。
我们想要验证SpotifyService根据给定的TRACK_ID调用的是正确的URL，因此我们要做的就是验证程序运行时的URL就是我们所期望的URL。如何获取URL？假设某个连接是c，我们可以从c.request.url里面得到。因此我们的c.request.url就应该是字符串：'https://api.spotify.com/v1/tracks/TRACK_ID'
```
expect(c.request.url).toBe('https://api.spotify.com/v1/tracks/TRACK_ID');
```
当我们的测试运行的时候，如果请求的URL不匹配的话，这个测试就会fail。
既然我们已经验证了我们的URL是正确的，我们接下来就要返回一个响应。我们可以通过创建一个新的ResponseOptions实例来完成这个。这里我们来验证它会返回一个JSON字符串：{"name":"felipe"}作为响应体。

```
let response = new ResponseOptions({body: '{"name": "felipe"}'});
```
最后我们把连接的response换成一个我们创建的ResponseOptions实例。

```
c.mockRespond(new Response(response));
```
>Note:一个有趣的事情，subscribe的回调函数可以相当复杂，你可以根据URL，query的变量的不同，做一些条件分支，或者其他任何你可以从request对象中获取的信息。
>这使我们能够编写测试几乎每一个可能的情况下，我们的代码可能会遇到。

现在我们已经设置好了一切东西，只需要用TRACK_ID作为参数来调用getTrack方法，同时追踪res变量的响应内容。
```
spotifyService.getTrack('TRACK_ID').subscribe((_res) => {
   res = _res;
});
```

如果我们在这里就结束了我们的测试，我们就需要等待HTTP调用，
#测试组件的路由



