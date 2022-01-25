npx create-react-app my-app --template typescript

# or

yarn create react-app my-app --template typescript


import React from 'react'
import { BrowserRouter, Switch, Route, Redirect } from 'react-router-dom'
import Test from 'app/pages/CountrySearch'

import Navbar from 'app/components/Navbar'
import { Routes } from 'app/utils/enums/routes'
import { ThemeProvider } from '@mui/material'
import appTheme from 'app/configs/theme'

const App: React.FC = () => {
  return (
    <BrowserRouter>
      <ThemeProvider theme={appTheme}>
        <Navbar />
        <Switch>
          <Route exact path={Routes.Home} component={Test} />

          <Redirect to={Routes.Home} />
        </Switch>
      </ThemeProvider>
    </BrowserRouter>
  )
}
export default App


import {
  INTERNAL_SERVER_ERROR,
  SOMETHING_WENT_WRONG,
} from 'app/utils/constants'
import { HttpStatusCodes } from 'app/utils/enums/http-status-codes'
import axios, { AxiosError, AxiosResponse } from 'axios'

const httpClient = axios

httpClient.interceptors.response.use(
  (response: AxiosResponse) => response,
  (error: AxiosError) => {
    switch (error.response?.status) {
      case HttpStatusCodes.Unauthorized:
      case HttpStatusCodes.BadRequest:
        break
      case HttpStatusCodes.InternalServerError:
        if (process.env.NODE_ENV === 'development') {
          console.log(INTERNAL_SERVER_ERROR)
        } else {
          console.log(SOMETHING_WENT_WRONG)
        }
        break
      default:
        break
    }
    return Promise.reject(error)
  }
)

export default httpClient


export enum HttpStatusCodes {
  Ok = 200,
  BadRequest = 400,
  Unauthorized = 401,
  NotFound = 404,
  InternalServerError = 500,
}

const testHttpClient = httpClient.create({
  baseURL: TEST_API_BASE_URL,
})

const getAll = (): Promise<AxiosResponse<Itest[]>> =>
  testHttpClient.get(`/all`)

export const testService = {
  getByName,
  getAll,
}
export default testService
