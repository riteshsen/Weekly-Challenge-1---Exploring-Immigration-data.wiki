Welcome to the Weekly-Challenge-1---Exploring-Immigration-data wiki!

# Transforming the data in csv to a dataframe

    import pandas as pd
    import numpy as np
    import matplotlib.pyplot as plt

    pd.options.display.max_columns = 25
    pd.options.display.width = 100
    %matplotlib inline

    immigration_data_raw = pd.read_csv("H-2-certification-decisions.csv", low_memory = False)
    # Low_memory: Tip received from nickdudaev, Thanks Nick!
    immigration_data.head(10)


