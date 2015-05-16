# Loaders
CPOrm has built in support for loaders, and attempts to do a lot of the boiler plate work for you. Included in the library is an easy way to load data using the android loader API, and a cursor adapter that will make it easy to implement best practices with view recycling.

Here is one example of how easy it can be to create a new loader
```java
public class ExampleActivity implements LoaderManager.LoaderCallbacks<Cursor> {

@Override
    public Loader<Cursor> onCreateLoader(int i, Bundle bundle) {

        Select selectUser = Select.from(User.class);
        Select selectRole = Select.from(Role.class) //Specify the class to select from
                .include("_id") //Restrict the selection to only required columns
                .and() //Add a new criterion
                .greaterThan("_id", 0); //Specify the criterion column, type and value
        selectUser.and().in("role_id", selectRole); //Add role selection as inner query
        selectUser.limit(1000); //Limit the select to 1000 records

        CPOrmLoader<User> userCPOrmLoader = new CPOrmLoader<>(this, selectUser);//Give the select to the cursor loader to load the data
        userCPOrmLoader.setUpdateThrottle(200); //Set an update throttle because we will be inserting a lot of data causing frequent changes

        return userCPOrmLoader;
    }

    @Override
    public void onLoadFinished(Loader<Cursor> loader, Cursor cursor) {

        adapter.changeCursor(cursor);
    }

    @Override
    public void onLoaderReset(Loader<Cursor> loader) {

        adapter.changeCursor(null);
    }

}
```

Another easy way might be to use the loader call back classes, this is a very basic loader listener that just changes the cursor a list adaptor
```java
CPOrmCursorAdaptor cursorAdaptor = new ExampleCursorAdaptor(this, android.R.id.layout.simple_list_item_1);
listView.setAdapter(cursorAdaptor);
LoaderManager loaderManager = getLoaderManager();
CPOrmLoaderCallback callback = new CPOrmLoaderCallback<User>(this, cursorAdaptor, Select.from(User.class));

loaderManager.initLoader(0, Bundle.Empty, callback);
```

The Cursor Adapter class can be extended to implement an easy to use cursor adapter, this class will handle the creation of the View Holder and the views, all you will have to do is set the view data. This class uses best practices for handling android view recycling and all the other smooth scrolling goodness that comes with it.
```java
public class ExampleCursorAdaptor extends CPOrmCursorAdaptor<User, ExampleCursorAdaptor.ViewHolder> {


    public ExampleCursorAdaptor(Context context) {

        super(context, android.R.layout.simple_list_item_1);
    }

    @Override
    public ViewHolder createViewHolder(View view) {

        return new ViewHolder(view);
    }

    @Override
    public void setViewInformation(ViewHolder viewHolder, User information) {

        viewHolder.textView.setText(information.getUserName());
    }

    protected static class ViewHolder {

        final TextView textView;
        
        ViewHolder(View view) {

            textView = (TextView) view.findViewById(android.R.id.text1);
        }
    }

}
```
Because the cursor adapter uses a CPOrm Cursor, we get the advantage of object caching that comes along with it, all inflated model objects are cached in the cursor using Soft References, so once it has been inflated, all lazy loaded fields in the object is kept in memory and can be re used when setting view information.


