Use `RxObservable` annotation on existing method:
```
    @RxObservable
    public String getValue(String whut) {
        return "hello";
    }
```
Use generated observable:
```
 RxApi.getInstance().getValueRx("Hello")
                .subscribeOn(Schedulers.io())
                .observeOn(AndroidSchedulers.mainThread())
                .subscribe(new Observer<String>() {
                    @Override
                    public void onSubscribe(@NonNull Disposable d) {

                    }

                    @Override
                    public void onNext(@NonNull String s) {
                        //prints hello
                        System.out.println(s);
                    }

                    @Override
                    public void onError(@NonNull Throwable e) {

                    }

                    @Override
                    public void onComplete() {

                    }
                });
```

<b>Options:</b>
1) [Defer:](http://reactivex.io/documentation/operators/defer.html)
```
    @RxObservable(defer = true)
    public Integer getInteger() {
        return 55;
    }
```
2) [SubscribeOn](http://reactivex.io/documentation/operators/subscribeon.html) and [ObserveOn:](http://reactivex.io/documentation/operators/observeon.html)
```
    @RxObservable(subscribeOn = Schedulers.IO, observeOn = Schedulers.NEW_THREAD)
    public Integer getInteger() {
        return 55;
    }
```