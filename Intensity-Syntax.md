Intensity fields, used in the scene config and the ProPresenter config, can be used to specify percentages on a per fixture basis.

To specify an intensity for all fixtures assigned to the scene, simply use the percentage:
```yml
intensity: 60%
```

To modify the intensity for specific fixtures use `fixture_ids:percentage` separated by semicolons. 
This intensity has 1 and 5 at 40%, 2 and 4 at 50%, and the rest of the fixtures at 60%:
```yml
intensity: 1,5:40%;2,4:50%;60%
```