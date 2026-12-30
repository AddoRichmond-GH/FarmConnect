# FarmConnect Deployment Notes

## Previous Deployment

FarmConnect was previously deployed using AWS Elastic Beanstalk with Amazon RDS. The project repository retains the application source and its earlier deployment context.

## Current Availability

The earlier hosted deployment is currently unavailable following an AWS account suspension. No live endpoint is claimed by this documentation.

## Production Readiness Checklist

Before redeploying:

1. Rotate any database credential that was committed in the repository's earlier history or used outside a disposable local environment.
2. Generate a unique `SECRET_KEY` and store it in the deployment environment's secret configuration.
3. Use a dedicated least-privilege database user.
4. Set `FLASK_DEBUG=0`.
5. Configure HTTPS and secure session-cookie settings for the production domain.
6. Verify database migrations, backups, and restore procedures.
7. Run authentication, authorization, CSRF, and order-workflow regression tests.
8. Review uploaded-file handling, logging, monitoring, and error responses.

This document records deployment experience and preparation steps; it does not imply that a new deployment has been completed.
