Add `circle.yml` to the repository and that will do. Otherwise the admin will have to allow `Circle CI` integration to the Github organization.

Here's a template:
```yaml
version: 2

jobs:
  build:
    working_directory: ~/[repository_name]
    docker:
      - image: circleci/python:3.6.1

    steps:
      - checkout
      - restore_cache:
          key: deps1-{{ .Branch }}-{{ checksum "requirements.txt" }}
      - run:
          command: |
            python3 -m venv venv
            . venv/bin/activate
            pip install -r requirements.txt
      - save_cache:
          key: deps1-{{ .Branch }}-{{ checksum "requirements.txt" }}
          paths:
            - "venv"
      - run:
          name: Running tests
          command: |
            echo Running tests
            . venv/bin/activate
            python setup.py test
      - store_artifacts:
          path: test-reports/
          destination: [random_name_for_test_reports]
```