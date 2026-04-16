# Sentiment Analysis for Multimodal data

## Requirement
The code is built with following libraries:
- pytorch
- scikit-learn
- einops
- ftfy
- regex
- pandas
- orjson
- h5py
- wandb
- tqdm
- rich
- termcolor

Extra setup is required for data preprocessing. Please refer to [preprocessing](preprocessing/).

## Usage
### Testing

We follow the linear-probe evaluation protocol employed in CLIP.
To test the pre-trained model on a specific dataset, run
```
python linear_eval.py \
  --dataset <dataset_name> \
  --ckpt-path <path_to_the_pretrained_model>
```

### Training

To do training on the YouTube video dataset with default settings, run
```
python main.py \
  --video-path <path_to_the_video_frames_folder> \
  --caption-path <path_to_the_video_caption_folder> \
  --sentiment-path <path_to_the_sentiment_logits_file> \
  --index-path <path_to_the_index_file>
```
