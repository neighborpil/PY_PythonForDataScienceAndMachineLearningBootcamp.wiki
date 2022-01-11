#!/usr/bin/env python
# coding: utf-8

# In[1]:


import numpy as np
import pandas as pd


# In[2]:


from numpy.random import randn


# In[3]:


np.random.seed(101)


# In[4]:


df = pd.DataFrame(randn(5,4),['A','B','C','D','E'], ['W','X','Y','Z'])


# In[5]:


df


# In[6]:


df['W']


# In[7]:


type(df['W'])


# In[8]:


df[['W','Z']]


# In[9]:


df['new'] = df['W'] + df['Y']


# In[11]:


df


# In[15]:


df.drop('new', axis=1, inplace=True)


# In[16]:


df


# In[17]:


df.drop('E', axis=0)


# In[18]:


df.shape


# In[19]:


df['Y']


# In[20]:


#Select Rows


# In[22]:


df.loc['C'] # return as a series


# In[23]:


df.iloc[2]


# In[25]:


df.loc['B','Y']


# In[26]:


df


# In[27]:


df.loc[['A','B'],['W','Y']]

