# 3rd Party Library
[TOC]
## Bring in a new 3rd party library
- Write down the library in pip-requirements.txt.
- Run the following test to ensure correct import order
`./scripts/run_tests.sh -t /Users/liaoshi/Peloton/api/tests/test_pip_requirements.py`

## Install 3rd party libraries 
### In dev
```
supervisorctl stop all
. env/bin/activate
pip install -r pip-requirements.txt
deactivate
supervisorctl start all
```

## Change a 3rd party library
If you need to make some change to a 3rd party library. **DO NOT** copy and paste and edit the files. Instead, ask KZ or Yony to fork the 3rd party library to our repo.

And use mixin, subclassing or monkey patching to make changes.

Mixin: if the 3rd party library function you need has no bad side-effect, you can define a new class, has the 3rd party class as an attribute of your new class, and directly call the function from there.

Subclassing: If the 3rd party function you need do have unwanted side-effects, then probably the best way is to define a new class, subclass from the 3rd party class you need, and overwrite the functions as needed.

Monkey patching: Like mock patching, so that you can change some of the behaviors of a function or a class. For example, you can trick the 3rd party class to think that they are saving something to a file while in fact you have overwrite that part to saving to a database. Quite painful to implement I would say, so do this only as a last choice.