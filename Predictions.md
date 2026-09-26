### Overview
Bounding Box Editor can get bounding box predictions from your own object detection model, served by [TorchServe](https://pytorch.org/serve/) or [LitServe](https://github.com/Lightning-AI/LitServe), and add them as annotations for the current image. For example this allows the following general workflow to assist you in your annotation work:

1. Load the images you want to annotate in Bounding Box Editor.
2. Manually create annotations for a number of images.
3. Once you have created a sufficient number of annotations, export them in the format appropriate for your model.
4. Train the model using the manually created ground-truth annotations.
5. Serve the model using TorchServe or LitServe.
6. Connect Bounding Box Editor to your inference server.
7. Perform predictions on the remaining (not manually annotated) images and use them as hints to speed up the annotation procedure.

### TorchServe setup
To set up a local TorchServe server please refer to the instructions at the [TorchServe Github repository](https://github.com/pytorch/serve/). The predictions are expected in the output format of TorchServe's object detector handler: a list with one entry per box, mapping the category name to the box's `[xmin, ymin, xmax, ymax]` pixel coordinates, plus a `score`:
```json
[{"cat": [12.0, 30.5, 200.0, 180.0], "score": 0.93}]
```

### LitServe setup
> [!NOTE]
> New in the next release.

LitServe does not prescribe a request or response format, so the server's `LitAPI` has to use the one Bounding Box Editor expects:
* **Request:** the image is uploaded as a file in the multipart form field `data`.
* **Response:** the same JSON format as for TorchServe (see above).

Install LitServe together with `python-multipart`, which LitServe needs to receive file uploads.

#### Example
The following example serves torchvision's pretrained Faster R-CNN model (`pip install litserve python-multipart torch torchvision pillow`). `decode_request` reads the uploaded image from the `data` field, and `encode_response` returns one entry per detected object in the expected format:
```python
import litserve as ls
import torch
from PIL import Image
from torchvision.models.detection import FasterRCNN_ResNet50_FPN_V2_Weights, fasterrcnn_resnet50_fpn_v2


class ObjectDetectionAPI(ls.LitAPI):
    def setup(self, device):
        weights = FasterRCNN_ResNet50_FPN_V2_Weights.DEFAULT
        self.model = fasterrcnn_resnet50_fpn_v2(weights=weights).eval().to(device)
        self.transform = weights.transforms()
        self.categories = weights.meta["categories"]
        self.device = device

    def decode_request(self, request):
        return Image.open(request["data"].file).convert("RGB")

    def predict(self, image):
        with torch.no_grad():
            return self.model([self.transform(image).to(self.device)])[0]

    def encode_response(self, output):
        return [{self.categories[label]: box.tolist(), "score": score.item()}
                for box, label, score in zip(output["boxes"], output["labels"], output["scores"])]


if __name__ == "__main__":
    ls.LitServer(ObjectDetectionAPI()).run(port=8000)
```

Start it with `python server.py` (or whatever you named the file). The first start downloads the model weights. Then choose *LitServe* in the [inference settings](#litserve) with address `http://localhost`, port `8000` and endpoint path `/predict`.

### Configuration
The server connection and the prediction settings are configured in the `Inference` category of the settings window (`File` > `Settings`, <kbd>Ctrl</kbd>+<kbd>,</kbd> (<kbd>Cmd</kbd>+<kbd>,</kbd> on Mac)). First switch on `Enable inference`, then choose the server type.

#### TorchServe

<p align="center">
  <img src="demo-media/inference_settings.png" height=350 />
  <br>
  <em>Inference settings for TorchServe</em>
</p>

Provide the addresses and ports of your TorchServe inference and management servers. With a local TorchServe setup, by default, the inference API listens on localhost port 8080 and the management API on port 8081; the fields are pre-filled with these defaults.
After having specified the server addresses, click on the `Select` button in the `Model` row. This will fetch and (if possible) list all models registered with the management server. From the list of models you can select the model you want to use for the predictions.

#### LitServe

<p align="center">
  <img src="demo-media/inference_settings_litserve.png" height=350 />
  <br>
  <em>Inference settings for LitServe</em>
</p>

Provide the address and port of your LitServe server (LitServe's default port is 8000) and the `Endpoint path` of your `LitAPI` (its `api_path`, `/predict` by default). If the server requires an API key (i.e. `LIT_SERVER_API_KEY` is set on the server), enter it in the `API key` field; it is sent in the `X-API-Key` header. Click `Check` to test the connection: the program reports whether the server is reachable and ready, or why not (e.g. a missing or invalid API key). LitServe has no model registry, so no model needs to be selected.

#### Prediction and preprocessing settings
* **Minimum score:** predictions with a lower score are not added.
* **Merge categories:** if ticked, predicted categories are matched with existing categories case-insensitively.
* **Resize images:** the image can be resized before it is sent to the server (optionally keeping its aspect ratio).

### Performing predictions
Once you have successfully applied your chosen settings, a `Predict` button will appear on the right side of the image toolbar (after an image folder was loaded). Clicking on this button will - after preprocessing - send the currently shown image to the inference server, where the prediction is performed using your model. If the prediction was successful, the predicted bounding boxes will be added to the image; predictions can be undone like any other change. If the prediction fails (e.g. because the server is not reachable), a report shows the reason.
