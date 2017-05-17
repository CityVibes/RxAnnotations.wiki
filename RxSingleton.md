Use `RxSingle` annotation on existing method:
```
    @RxSingle
    public Float getFloat() {
        return 0.5f;
    }
```
Use generated single:
```
RxApi.getInstance().getIntegerRx()
                .subscribeOn(Schedulers.io())
                .observeOn(AndroidSchedulers.mainThread())
                .subscribe(new Consumer<Integer>() {
                    @Override
                    public void accept(@NonNull Integer integer) throws Exception {
                        //Shows getInteger() result
                        Toast.makeText(MainActivity.this, "Integer value is: " + integer, Toast.LENGTH_SHORT).show();
                    }
                });
```

<b>Options:</b>
1) [Defer:](http://reactivex.io/documentation/operators/defer.html)
```
    @RxSingle(defer = true)
    public Float getFloat() {
        return 0.5f;
    }
```
2) [SubscribeOn](http://reactivex.io/documentation/operators/subscribeon.html) and [ObserveOn:](http://reactivex.io/documentation/operators/observeon.html)
```
    @RxSingle(subscribeOn = Schedulers.IO, observeOn = Schedulers.NEW_THREAD)
    public Float getFloat() {
        return 0.5f;
    }
```