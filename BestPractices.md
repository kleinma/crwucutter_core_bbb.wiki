# Best Practices

Some things that we've seen people do that are a bad idea:

### Git

```
git add .
```

This is very poor practice. You should use 'git gui' to review changes to be added to the commit. From the command line, you can use 'git status' to view changed files and 'git add' individual ones.

### C++

First, note that while the C++ advice here and in the style guides applies to our project and pretty much any other C++ development project, a few of the items wouldn't apply to an embedded C project. In particular I am thinking of the advice regarding `volatile` and `unsigned` although it may apply to other points too; I mention this because it may go against what you are used to if you come from an embedded C background.

Coding Standards - we have them and we have them for a reason! They are on the Bitbucket Wiki under 'Coding Standards'. We follow the ROS and Google C++ style guides. Many of the things mentioned here are in the style guides.

Tabs - don't use tab characters. Indents are 2 spaces. You should configure your editor of choice to enforce this for you. If you don't know how, ask Chris or Devin.

```
volatile
```

Don't use `volatile`. `volatile` is intended for use in memory-mapped I/O. In particular, `volatile` is not a safe way to ensure that you see updates to a variable if it is updated by another thread. You should use locking using boost mutexes, compiler intrisics for memory barriers, or C++11 `std::atomic<>` types.

```
for (unsigned int = ...)
```

Unsigned types should be reserved for bit patterns and low-level manipulation, and cases where you need well-defined overflow semantics.
Using unsigned types in loop iteration is bad practice, is potentially slower and makes certain classes of bugs more likely.

If you are iterating against the size of e.g. a `std::vector` container, the least bad option is probably to use a cast:

```
for (int i = 0; i < (int)v.size(); ++i)
```

You could also use iterators in this case.

See the (Google Style Guide section on Integer Types)[http://google-styleguide.googlecode.com/svn/trunk/cppguide.xml?showone=Integer_Types#Integer_Types]

```
using namespace std;
```

This imports far too many definitions into the current namespace. If you want to, you can explicitly refer to individual elements of the namespace:

```
using std::vector;
```

```
do_thing1();
// do_thing2(); // Maybe don't do thing 2??
do_thing3();
```

Don't comment out code. If you think you will need to go back and refer to the code in future, that is what Git is for. If you have good reason to need to sometimes enable or disable part of the code, use `#if 0` and `#endif`:

```
do_thing1();
#if 0
do_thing2();
#endif
do_thing3();
```

Code in comments is still acceptable if it is documenting intended usage. Unused parameters in a function declaration or definition can also be commented out with `/* */`; this both makes it obvious that they are unused, and prevents unused variable warnings.

### ROS

```
ros::NodeHandle nh_fooPub;
ros::NodeHandle nh_barSub;
```

You don't need to create a `NodeHandle` for every topic; one is enough. The best reason to use more than one `NodeHandle` is to create a private one to accept parameters which can be set from the command line or a launch file:

```
ros::NodeHandle priv_nh("~");
double rate_hz = 10.0;
priv_nh.getParam("rate_hz", rate_hz);
```

### General Development

Don't copy paste whole files or large chunks of code around!

- If you are copy-pasting because you're making a new version of something, the old version will still be around in the Git history if someone needs to refer to it.

- If you are copy-pasting because you're making a different version of something and you need both the new and old ones, you should factor the common functionality using one of the reuse mechanisms provided by the relevant language. C++, Python, launch files, whatever it is, odds are there are reuse mechanisms available that are a superior alternative.

- If you are copy-pasting because you want to change some parameters, and you want to commit versions with several parameter settings, you should consider ros parameters, which can be set from the command line or launch files; or configuration files with yaml-cpp.

- If you are copy-pasting code from another package, you should either reference it directly, or talk to the owner of the package about your common needs and make a library package your packages can both depend on.

- If you are copy-pasting the same code on several lines changing just one value, consider whether you can use a loop instead.

- If you are copy-pasting the same code within a file, consider whether you can use a function instead.

- If you are copy-pasting code between branches, you should be merging between the branches instead.

- If you are still think you need to copy-paste code or files after all these warnings, ask Chris or Devin.

### Good C++ Articles

- [C++ Pitfalls](http://blog.davidecoppola.com/2013/09/11/cpp-pitfalls/)