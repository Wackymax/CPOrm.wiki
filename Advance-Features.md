# Advance Features
CPOrm has some other advance features that make it easier to work with android content providers. Some of the features have already been discussed in the Select and Loader pages. 

### Sync
CPOrm supports syncing code using the androids Sync Adapters. The nice thing is android will schedule a sync to occur when any data changes occur in your database. When syncing information you don't want to make changes to the data letting android schedule the sync again, for this reason making updates in the sync adapter, you must use the CPSync helper to update information in the ORM, this will tell the ORM not to notify android of data changes to be sync.
```java
//Inserts
CPSyncHelper.insert(Context context, ContentProviderClient provider, T... dataModelObjects);
CPSyncHelper.update(Context context, ContentProviderClient provider, T dataModelObject);
CPSyncHelper.updateColumns(Context context, ContentProviderClient provider, T dataModelObject, String... columns);
CPSyncHelper.delete(Context context, ContentProviderClient provider, T dataModelObject)
```
These are all the basic crud operations that can be used when syncing information.  You will notice the update has extra method that will allow you to specify columns, this can be helpful if you have columns that should not trigger changes to content providers, causing them to update when a sync occurs. This can sometimes be the case if you have some sync specific columns that is never shown to the user, like a sync time stamp. In addition to specifying the single column to update, you need to flag the column to not notify of changes.
```java
public class User {

    @Column(notifyChanges = false)
    private Date syncTimeStamp;
}
```

### Views
CPOrm supports the creation of views. Views are created like any other table model, with the exception that they must implement the table view interface.
```java
@Table
public class UserRole implements TableView {

    @Override
    public String getTableViewSql() {

        return "SELECT U._ID, U.USER_NAME, R.ROLE_NAME FROM USER U INNER JOIN ROLE R ON U.ROLE_ID = R._ID";
    }
    
    @Column
    @PrimaryKey
    private int _id;
    @Column
    private String userName;
    @Column
    private String roleName;
}
```
Another added benefit of using CPOrm is that views can be notified of changes to their underlying data, all you need to do is register a change listener to model objects that the view references.
```java
@Table
@ChangeListeners(changeListeners = UserRole.class)
public class Role extends CPDefaultRecord<Role> {
}

@Table
@ChangeListeners(changeListeners = UserRole.class)
public class User extends CPDefaultRecord<User> {
}
```

### Index
CPOrm supports the creation of indexes on tables. Indexes can also be inherited from super classes, so if you have models extending a super class, they will also inherit the creation of the indexes for that model
```java
@Indices(indices =
        {
                @Index( indexName = "IDX_SYNC_TIMESTAMP", indexColumns = {"sync_timestamp"})
        })
public abstract class SyncModel extends CPDefaultRecord<SyncModel> {

    @Column
    private Date syncTimestamp;
}
```