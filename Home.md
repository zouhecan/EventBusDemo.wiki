Welcome to the EventBusDemo wiki!

 desc: 通过EventBus（Android的发布/订阅事件总线），实现Activity与Activity、Activity与Fragment之间互相传值
 *
 * 代替：直接通过intent包裹Extra值来进行Activity传值
 *
 * 代替：直接通过构建Bundle后setArguments(bundle)进行Fragment传值
 *
 * 功能好处：EventBus可以直接传递一个没有序列化的对象数据，而intent与Bundle传的对象必须要序列化（实现Parcelable接口）
 *
 * 性能好处：代码的可读性更好，耦合度更低，eventBus开销更小
 *
 * EventBus的github地址: https://github.com/greenrobot/EventBus
 *
 * 注意事项：接收方完成register和receive，发送方完成post，每一个post前一定要保证对应的register已经完成，否则接收不到数据
 *
 * 注意事项：接收函数可以自定义命名，但是一定要用注解@Subscribe(threadMode = ThreadMode.MAIN，否则会crash