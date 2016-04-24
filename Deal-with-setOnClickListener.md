if you `setOnClickListener` to `GLSurfaceView`, the drag event need be intercept in parent layout,
so use `TouchFixLinearLayout` to wrap the `GLSurfaceView`
```java
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MD360PlayerActivity">
...
   <com.asha.md360player4android.TouchFixLinearLayout
       android:id="@+id/touchFix"
       android:orientation="horizontal"
       android:layout_width="match_parent"
       android:layout_height="match_parent">
      <android.opengl.GLSurfaceView
          android:id="@+id/surface_view1"
          android:layout_weight="1"
          android:layout_width="0dp"
          android:layout_height="match_parent" />
      <android.opengl.GLSurfaceView
          android:id="@+id/surface_view2"
          android:layout_weight="1"
          android:layout_width="0dp"
          android:layout_height="match_parent" />
   </com.asha.md360player4android.TouchFixLinearLayout>
...
</RelativeLayout>

```
`TouchFixLinearLayout` is a simple layout, let the `TouchFixHelper` handler the `onInterceptTouchEvent` and `setOnTouchListener`
```java
public class TouchFixLinearLayout extends LinearLayout {

    private TouchFixHelper mHelper = new TouchFixHelper();

    ...

    @Override
    public boolean onInterceptTouchEvent(MotionEvent event) {
        return mHelper.onInterceptTouchEvent(this, event);
    }

    @Override
    public void setOnTouchListener(OnTouchListener l) {
        super.setOnTouchListener(l);
        mHelper.setOnTouchListener(l);
    }
}

```

```java
// touch event
findViewById(R.id.touchFix).setOnTouchListener(new View.OnTouchListener() {
    @Override
    public boolean onTouch(View v, MotionEvent event) {
        return mVRLibrary.handleTouchEvent(event);
    }
});
```

And then, you can use `setOnClickListener`
```java
findViewById(R.id.bitmap_button).setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View v) {
        Uri uri = getDrawableUri(R.drawable.texture);
        MD360PlayerActivity.startBitmap(DemoActivity.this, uri);
    }
});
```
