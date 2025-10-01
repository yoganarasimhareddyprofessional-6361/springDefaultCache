# 1. Spring default cache:

- Imagine your application does a **lot of repetitive work** — like checking the same data from the database again and again. This takes **time and resources**.
- Spring’s **caching** is like saying:

  🧠 *“Hey, if I’ve already done this before, let me just remember it and give you the answer quickly next time!”*

- Instead of querying the database each time, Spring stores the **result of a method** in a **temporary memory (cache)**. Next time the same method is called with the same input, it will skip the database and return the cached result.
- 💡 Example:

```java
@Cacheable("users")
public User getUserById(Long id) {
    // expensive DB call
    return userRepository.findById(id).get();
}
```

- First call: method runs, result is stored in cache.
- Next call with same `id`: Spring returns result from cache. No DB call!

---

### 🔧 Default Setup (Behind the Scenes)

- Spring uses a **`SimpleCacheManager`** with a **ConcurrentHashMap** in memory.
- You can plug in real caching providers like **EhCache, Redis, Caffeine, etc.** if you want more power later.

NOTE : here we will use the existing spring-jpa example created before.

- Step 1: create a CRUD application/ here we are reusing old application to implement caching.
  on top of main method annotate @EnableCaching

```java
package com.yog.test.springjpa;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cache.annotation.EnableCaching;

@SpringBootApplication
@EnableCaching
public class SpringJpaApplication {

    public static void main(String[] args) {
        SpringApplication.run(SpringJpaApplication.class, args);
    }

}

```

- Step 2:  for caching getAllIventory Data

```java
   @Override
    @Cacheable("inventory")
    //    Caches the result of the method.
    //    Only called if the cache does not already contain the result i.e, during first call.
    public List<Inventory> getAllInventory() {
        return repo.findAll();
    }

```

- Step 3:  for caching getInventoryByID Data use key always use primary key as key in cache so data override will be avoided

```java
@Override
    @Cacheable(value = "inventory",key = "#id")
//    Caches the result of the method.
//    Only called if the cache does not already contain the result.
    public Inventory getInventoryById(int id) {
        Optional<Inventory> byId = repo.findById(id);
        return byId.orElse(null);
    }
```

- Step 4:  for caching updateInventory Data

```java
@Override
//    @CachePut – Use it for Update
//    Method always executes, and updates the cache with the new result
    @CachePut(value = "inventory",key = "#inventory.id")
    public Inventory updateInventory(int id, Inventory inventory) {
        //        for update
        Optional<Inventory> byId = repo.findById(id);
        //        1st :get repo by id
        //2nd : if repo has data then update by using save operation
        if (byId.isPresent()) {
            Inventory inventory1 = byId.get();
            inventory1.setName(inventory.getName());
            inventory1.setDescription(inventory.getDescription());
            inventory1.setPrice(inventory.getPrice());
            return repo.save(inventory1);
        }
        return null;
    }
```

- Step 5:  for caching deleteInventory  Data

```java
 @Override
//    @CacheEvict – Use it for Delete
//    Removes the data from the cache when the method is called.
    @CacheEvict(value = "inventory",key = "#id")
    public String deleteInventoryById(int id) {
        repo.deleteById(id);
        return "Inventory deleted";
    }
```

- Step 6:  for caching addInventory  Data

```java
   @Override
    @CachePut(value = "inventory",key = "#inventory.id")
//    Optional – Evict or Refresh Cache on Create
//    Usually, you’ll evict a cached list when you create a new user.
    //@CacheEvict(value = "userList", allEntries = true)
    public Inventory addInventory(Inventory inventory) {
        return repo.save(inventory);
    }

```

### 📝 Summary: What Annotations to Use

| Operation | Annotation | Example |
| --- | --- | --- |
| Read | `@Cacheable` | Get user by ID |
| Update | `@CachePut` | Update user info |
| Delete | `@CacheEvict` | Remove user from cache |
| Create | `@CachePut` or `@CacheEvict` | Add user to cache or clear list cache |
- Use `key = "#id"` or SpEL (Spring Expression Language) to define unique cache keys.
- Use `value = "cacheName"` to group cache entries.
- Combine multiple annotations for complex behaviors.