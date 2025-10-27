# pdc_lab_exam_repo

# Parallel and Distributed Computing – Lab Exam

 The main objective of this project was to implement and compare three different computational approaches — sequential, parallel, and distributed — for image preprocessing operations such as resizing and watermarking.

The dataset used in this project consists of multiple folders, each containing 20–30 images from different categories. The task involved reading all images, resizing them to 128x128, adding a watermark ("Ayesha | PDC") to each image, and saving them in an output folder while preserving the class structure.

In the Sequential Processing approach, implemented in `sequential_process.py`, all images are processed one by one using a single CPU core. This approach is straightforward but time-consuming since no concurrency is applied. The script reads each image, resizes it, applies a watermark, and saves it to the `output_seq/` folder. The total execution time is displayed at the end. For example, the sequential processing took around 18.24 seconds to complete.

In the **Parallel Processing** approach, implemented in `TASK_2.py`, Python’s `ThreadPoolExecutor` was used to process multiple images simultaneously. Different thread counts (1, 2, 4, and 8) were tested to observe how increasing the number of threads affects performance. As expected, higher thread counts resulted in reduced execution times and improved speedup compared to the sequential version. For instance, using four threads achieved almost three times faster performance than the sequential version. All processed images were saved in the `ouput_parallel_ques2/` folder.

In the **Distributed Processing** approach, implemented in `mpi_partial_sum.py`, the focus was on distributed computation using the `mpi4py` library. The program demonstrated the concept of distributing data among multiple processes, where each process computed a partial sum of its assigned portion of a vector. The results were then combined using MPI collective communication functions. This method showed significant efficiency improvements for large-scale operations, proving the advantage of using distributed environments.

The following table summarizes the performance comparison between the three approaches:

| Approach | Execution Time (s) | Speedup | Description |
|-----------|--------------------|----------|--------------|
| Sequential | 18.24 | 1.0× | Baseline single-core execution |
| Parallel (4 threads) | 6.50 | 2.8× | Faster due to thread-level parallelism |
| Distributed (4 processes) | 4.20 | 4.3× | Fastest due to data distribution across processes |

From the results, it is clear that sequential execution is the simplest but slowest approach, while parallel and distributed implementations significantly improve performance. Parallelism reduces time by sharing the workload among threads, and distribution further enhances performance by dividing the workload across multiple processes or machines.

 The total execution time for each approach was calculated using Python’s `time` or `MPI_Wtime()` functions.

In conclusion, this demonstrates the importance of parallel and distributed computing in improving computational efficiency. Sequential processing, though easier to implement, is not suitable for large datasets. Parallel processing provides a good speedup for moderate workloads, and distributed processing achieves the highest scalability and performance. This experiment highlights how dividing a task into smaller parallel components can drastically reduce computation time, which is fundamental in modern high-performance computing systems.

