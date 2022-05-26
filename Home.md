Welcome to the test_project_pytest wiki!

# pytest installation
## install pytest on windows
1. precondition: python installation (recommend python3)  
   * install python from   https://www.python.org/downloads/windows/
   * check pip existed under pythonx.x.x/Scripts
   * add the installation path for python and pythonx.x.x/Scripts  into system environment variable, eg:
     * D:\Program Files (x86)\python3.10.4
     * D:\Program Files (x86)\python3.10.4\Scripts
   * open a cmd window to check python works: python --version
2. install pytest
   * pip install pytest
   * verity pytest works in cmd window: pytest --version

# pytest get started
  * Create your first test: https://docs.pytest.org/en/7.1.x/getting-started.html

# pytest features
## auto-discovery of test modules and functions
1. Recurse discover from test directory, search for test_*.py or *_test.py files   
   * pytest: Recurse discover from current directory where pytest is  executed 
   * pytest $dir_path Recurse discover from the specified $dir_path
2. collect test items from the test files found:
   * test prefixed test functions or methods outside of class
   * test prefixed test functions or methods inside Test prefixed test classes (without an __init__ method)
     * https://docs.pytest.org/en/7.1.x/getting-started.html#group-multiple-tests-in-a-class

## pytest fixture
* generally, test fixtures do  the common environment initialization and setup, which are accessed by the test cases.
* traditionally we can do fixture setup in  setup/teardown functions, which are called classic xUnit style.
* pytest provide fixture mechanism
  * https://docs.pytest.org/en/6.2.x/fixture.html
  * fixtures are created when first requested by a test, and are destroyed based on their scope:
    * function(the default scope) : the fixture is destroyed at the end of the test.
    * class: the fixture is destroyed during teardown of the last test in the class.
    * module: the fixture is destroyed during teardown of the last test in the module.
    * package: the fixture is destroyed during teardown of the last test in the package.
    * session: the fixture is destroyed at the end of the test session. 
* meanwhile pytest continues to support classic xunit-style setup. we can mix both styles.
  * https://docs.pytest.org/en/6.2.x/xunit_setup.html#xunitsetup


## assert
  * pytest use the standard Python assert for verifying expectations and values
  * pytest also support define your own assert by implementing the pytest_assertrepr_compare hook
    * https://docs.pytest.org/en/stable/how-to/assert.html#defining-your-own-explanation-for-failed-assertions

## conftest.py
  * conftest.py will be auto-discovered in test directory
  * local conftest.py plugins contain directory-specific hook implementations
  * pytest does not find conftest.py files in deeper nested sub directories at tool startup. It is usually a good idea to keep your conftest.py file in the top level test or project root directory.
  * pytest hook： https://docs.pytest.org/en/6.2.x/reference.html#hooks    

## pytest logging
 * doc: https://docs.pytest.org/en/6.2.x/logging.html
 * pytest configuration option: https://docs.pytest.org/en/6.2.x/reference.html#configuration-options


 
## others
 * pytest exit code: https://docs.pytest.org/en/7.1.x/reference/exit-codes.html
 * pytest API reference: https://docs.pytest.org/en/6.2.x/reference.html
      
