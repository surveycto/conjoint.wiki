If you are a Stata or R user, you might need to slightly reshape your data to be able to use the _conjoint_ (Stata) or _cjoint_ (R) commands.

Here is a quick starting guide to use your data in Stata:
1. Export your data in LONG format
2. Import your repeat group data (“Form Title-repeat group.csv”) and reshape it from wide to long:

```
*Import the CSV file from your export in LONG format
import delimited using "filepathname.csv"

*Drop unnecessary variables (optional)
drop parent_key key setofconjoint_repeat field1

*Reshape from wide to long so that each row represents a profile
reshape long bread meat veggie selected, i(unique_id) j(profile)
```

3. If you would like to include more details related to the respondent in your dataset, you will need to merge data from the main dataset (“Form Title.csv”) with the repeat group dataset (“Form Title-repeat group.csv”) based on the variable “resp_id”.

You can find a sample .do and export file in [this folder](https://github.com/surveycto/conjoint/tree/master/extras/Stata%20Guidelines). 
