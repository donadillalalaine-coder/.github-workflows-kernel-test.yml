# .github-workflows-kernel-test.yml
CI/CD pipelines - Automated kernel testing and validation workflows
name: Kernel Build & Test

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
      - name: Download code
        uses: actions/checkout@v4

      - name: Install tools needed to build
        run: |
          sudo apt-get update
          sudo apt-get install -y build-essential bc flex bison libssl-dev libelf-dev

      - name: Configure kernel
        run: |
          cd kernel
          make defconfig

      - name: Build kernel
        run: |
          cd kernel
          make -j$(nproc)

      - name: Run tests
        run: |
          cd kernel/tools/testing/selftests
          make -j$(nproc)
          make run_tests

      - name: Save test results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-results
          path: ./kernel/tools/testing/selftests/output/
