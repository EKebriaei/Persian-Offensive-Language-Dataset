# Persian Offensive Language Detection Dataset

A manually annotated dataset of ~38,000 Persian tweets for offensive and hate speech detection.

## Dataset Description

- **Size**: 38,000 annotated Persian tweets
- **Classes**: Not-Offensive (0-NO), Offensive (1-Offensive), Hate Speech (2-Target Group)
- **Language**: Persian/Farsi

## Files

- `persian_train.xlsx` - train dataset
- `persian_test.xslx` - test dataset

## Data Format

| Column | Description |
|--------|-------------|
| index | Tweet ID |
| tweet | Persian tweet text |
| class | Label (0-NO, 1-Offensive, 2-Religion, 2-Nationality, etc.) |

## Citation

```bibtex
@article{Kebriaei2024,
  author    = {Kebriaei, Emad and Homayouni, Ali and Faraji, Roghayeh 
               and Razavi, Armita and Shakery, Azadeh and Faili, Heshaam 
               and Yaghoobzadeh, Yadollah},
  title     = {Persian offensive language detection},
  journal   = {Machine Learning},
  volume    = {113},
  number    = {7},
  pages     = {4359--4379},
  year      = {2024},
  doi       = {10.1007/s10994-023-06370-5}
}
```

**Paper**: https://doi.org/10.1007/s10994-023-06370-5

## License

CC BY 4.0

## Contact

For questions, contact: emad.kebriaei@ut.ac.ir
