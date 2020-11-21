## 트렌드

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/9a9916a1-c6b1-4629-bca6-3bbb5360e5c1/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/9a9916a1-c6b1-4629-bca6-3bbb5360e5c1/Untitled.png)

## Express에서의 사용

[아하 REST API 서버 개발 (13)](https://medium.com/aha-official/%EC%95%84%ED%95%98-rest-api-%EC%84%9C%EB%B2%84-%EA%B0%9C%EB%B0%9C-13-b90f6007a8f9)

- Express에서 winston 을 사용하기 위해서는 미들웨어를 따로 만들어야 한다.
- morgan은 express 미들웨어로 사용가능하도록 제작되어있다.
- Express-winston이라는 npm이 존재하지만 morgan 보다는 존재감이 확연히 낮다.
- 일단 morgan을 사용하지만 파일 저장은 winston을 시도해봄 (파일저장도 morgan에서 지원하는 것 같다. 후에 시도)

## 코드 설정

### Express

```jsx
import {
  Application,
  NextFunction,
  Request,
  Response,
  json,
  urlencoded,
} from 'express';
import cookieParser from 'cookie-parser';
import createError from 'http-errors';
import cors from 'cors';
import morgan from 'morgan';
import moment from 'moment';

import config from '../config';
import { logger, stream } from '../config/winston';
import HttpException from '../types/express/httpException';

export default ({ app }: { app: Application }): void => {
  config.mode === 'development'
    ? app.use(morgan('dev'))
    : app.use(morgan('combined', { stream }));

	...

  app.use((req, res, next) => {
    return next(createError(404, 'Not Found'));
  });

  app.use(
    (err: HttpException, req: Request, res: Response, _next: NextFunction) => {
      if (!err.status) {
        err = createError(err);
      }

      if (config.mode === 'production') {
        const errObj = {
          req: {
            headers: req.headers,
            query: req.query,
            body: req.body,
            route: req.route,
          },
          error: {
            message: err.message,
            stack: err.stack,
            status: err.status,
          },
        };

        logger.error(`${moment().format('YYYY-MM-DD HH:mm:ss')}`, errObj);
      }

      return res.status(err.status).json({ message: err.message });
    },
  );
};
```

### winston

```jsx
import fs from 'fs';
import winston from 'winston';

const logDir = __dirname + '/../../logs';

if (!fs.existsSync(logDir)) {
  fs.mkdirSync(logDir);
}

const infoTransport = new winston.transports.File({
  filename: 'info.log',
  dirname: logDir,
  level: 'info',
});

const errorTransport = new winston.transports.File({
  filename: 'error.log',
  dirname: logDir,
  level: 'error',
});

const logger = winston.createLogger({
  transports: [infoTransport, errorTransport],
});

const stream = {
  write: (message: string): void => {
    logger.info(message);
  },
};

export { logger, stream };
```

- moment는 자바스크립트에서 날짜설정을 쉽게해주는 모듈이다.
- (err, req, res, next) ⇒ {} 형식은 타입스크립트에서 지원해주지 않는 모양이다.
- morgan에 stream 형식을 추가할 경우 console이 뜨지 않는다.