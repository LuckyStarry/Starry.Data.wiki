# **Preparation**
Suppose we need to develop a blog system, and we decide to store the data into SQLite (and use **[Mono.Data.Sqlite](https://github.com/mattleibow/Mono.Data.Sqlite)**).

We want to save the blogs' info like this:
######BlogInfo
| ID | Title | Content | CreateUser | CreateTime |
| :-: | :-: | :-: | :-: | :-: |
| 1 | Hello World | This is a test content | 1 | 2016-12-16 |
| 2 | Hello Starry | This is a test content too | 1 | 2016-12-16 |

Also, we need save the writers' info:
######UserInfo
| ID | UserName | IsValid | CreateUser | CreateTime |
| :-: | :-: | :-: | :-: | :-: |
| 1 | Sun Bo | 1 | 1 | 2016-12-16 |
| 2 | Lucky Starry | 0 | 0 | 2016-12-16 |

The data is ready, let's begin coding.

We should set the config at first:
```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <system.data>
    <DbProviderFactories>
      <remove invariant="Mono.Data.Sqlite" />
      <add name="Mono Sqlite Data Provider" invariant="Mono.Data.Sqlite" description="ADO.NET 2.0 Data Provider for SQLite" type="Mono.Data.Sqlite.SqliteFactory, Mono.Data.Sqlite" />
    </DbProviderFactories>
  </system.data>
  <connectionStrings>
    <add name="BLOG" connectionString="Data Source=sqlite_blog.db;Version=3;New=True;" providerName="Mono.Data.Sqlite" />
  </connectionStrings>
</configuration>
```

Then we should define the class of Entities:
```C#
public class BlogInfo
{
	public int ID { set; get; }
	public string Title { set; get; }
	public string Content { set; get; }
	public int CreateUser { set; get; }
	public DateTime CreateTime { set; get; }
}

public class UserInfo
{
	public int ID { set; get; }
	public string UserName { set; get; }
	public int IsValid { set; get; }
	public int CreateUser { set; get; }
	public DateTime CreateTime { set; get; }
}
```
# How to query a recordset
# How to insert a data
# How to update/delete data(s)