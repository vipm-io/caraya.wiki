# Problem
When comparing equal numbers which have different representation (like, I32 and U32), assert "is equal" fails. Although, normal LabVIEW comparison passes. This behavior is not documented, nor is it expected by users; it's confusing.
![assert equal numbers](https://user-images.githubusercontent.com/1911151/39705700-75307f76-520f-11e8-951a-e8a3413b0d03.png)

Note: This was reported in [Issue #21](https://github.com/JKISoftware/Caraya/issues/21)

# Proposed Solution
* Deprecate Existing VI with Undesirable Behavior - The proposed solution is to deprecate the existing VI (remove it from the palette and change it's icon and documentation to reflect its deprecated status) so that users writing new code, will not add the existing VI to their newly created code/tests. Since the existing VI will still exist (even though it's not available on the palette), any existing code will continue to call the existing VI.
* Create a New VI with Desired Behavior - At the same time, we will create a new VI that implements the new, desired behavior of checking for equal value while ignoring type. This new VI will be added to the palette (in the same location the old/deprecated VI was in, previously.)

## Assumptions
* Everyone Has Already Worked Around the Bug (if impacted) - Nobody will have code in production that experiences this error and will rely on us to fix the issue (i.e. people won't let their tests fail because of this unexpected behavior). 
* Some May Rely on Existing Behavior - Some people may actually be relying on this behavior of failing the test if the type is different -- it's a low likelihood, but it's possible if a developer is writing a tool that is operating on variant data (a serialization tool, unit test framework, etc.) and trying to ensure data types match.

## About Deprecation
When we deprecate a VI, we want to achieve two main things:
1. We want users to not add the deprecated VI to any *new* code they create -- they should user the new VI.
2. We want existing users to easily notice existing calls to the deprecated VI, so that they can learn that calling it is no longer recommended. They should then be able to o easily learn about the new/recommended VI, and consider changing their code to use the new one.

## Considerations
* Performance: We don't want the new VI to be slower than the exiting VI -- Caraya was built to be lightweight and fast. To achieve this, we should probably only check the value-only based equality check (which will be slower), after the value+type check (which is fast) fails.

# Alternative Solutions
* Change the behavior of the existing VI so that it ignores type
  * Pros: Easy
  * Cons: Changes behavior of any existing tests and could cause problems for some users who rely on the type checking