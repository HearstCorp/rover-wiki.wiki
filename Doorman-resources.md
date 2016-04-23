from collections import OrderedDict

from django.conf import settings
from django.db import connection
from django.http import JsonResponse
from rest_framework import status
from rest_framework.mixins import ListModelMixin, RetrieveModelMixin
from rest_framework.response import Response
from rest_framework.viewsets import ModelViewSet, GenericViewSet, ViewSet

from brands.models import Brand, BusinessUnit, Locale, Site, Pool, PoolType
from brands.serializers import (BrandSerializer, BusinessUnitSerializer,
                                LocaleSerializer, SiteSerializer,
                                PoolSerializer, PoolTypeSerializer)
from rover_utils.mixins import (
    CreateIntermediateModelMixin, DestroyIntermediateModelMixin, IntermediateFilterMixin)
from rover_utils.mixins import InlineRelatedMixin


class NestedModelViewSet(ListModelMixin,
                         RetrieveModelMixin,
                         CreateIntermediateModelMixin,
                         DestroyIntermediateModelMixin,
                         IntermediateFilterMixin,
                         GenericViewSet):
    """
    A viewset that provides default `retrieve()` and `list()` actions
    and custom `create()`,  `destroy()`
    """
    pass


class NestedSiteViewSet(ListModelMixin,
                        IntermediateFilterMixin,
                        GenericViewSet):
    queryset = Site.objects.filter().select_related().all().prefetch_related('pools')
    serializer_class = SiteSerializer


class NestedPoolViewSet(ListModelMixin,
                        IntermediateFilterMixin,
                        GenericViewSet):
    queryset = Pool.objects.all().prefetch_related('sites')
    serializer_class = PoolSerializer


class BrandViewSet(InlineRelatedMixin, ModelViewSet):
    """
    name -- Brand name
    """
    queryset = Brand.objects.filter().all().prefetch_related('business_unit', 'sites',)
    serializer_class = BrandSerializer
    ordering_fields = ('id', 'name', 'business_unit', 'created_at', 'updated_at')
    filter_fields = ('name',)
    inline_depth = 1


class BusinessUnitViewSet(InlineRelatedMixin, ModelViewSet):
    """
    name -- Business unit name
    """
    queryset = BusinessUnit.objects.filter().all()
    serializer_class = BusinessUnitSerializer
    ordering_fields = ('id', 'name', 'created_at', 'updated_at')
    filter_fields = ('name',)
    inline_depth = 1


class LocaleViewSet(InlineRelatedMixin, ModelViewSet):
    """
    name -- Locale name
    url_path -- Locale URL path
    """
    queryset = Locale.objects.all()
    serializer_class = LocaleSerializer
    ordering_fields = ('id', 'name', 'language', 'country', 'url_path', 'created_at', 'updated_at')
    filter_fields = ('name', 'url_path')
    inline_depth = 1


class SiteViewSet(InlineRelatedMixin, ModelViewSet):
    """
    brand -- Brand ID
    locale -- Locale ID
    """

    queryset = Site.objects.filter().select_related().all().prefetch_related('pools')
    serializer_class = SiteSerializer
    ordering_fields = ('id', 'brand', 'locale', 'created_at', 'updated_at')
    filter_fields = ('brand', 'locale',)
    inline_depth = 1

    def destroy(self, request, *args, **kwargs):
        if settings.FEATURE_ALLOW_NEW_SITES_ON:
            return super(SiteViewSet, self).destroy(request, *args, **kwargs)
        else:
            return Response(status=status.HTTP_405_METHOD_NOT_ALLOWED)

    def create(self, request, *args, **kwargs):
        if settings.FEATURE_ALLOW_NEW_SITES_ON:
            return super(SiteViewSet, self).create(request, *args, **kwargs)
        else:
            return Response(status=status.HTTP_405_METHOD_NOT_ALLOWED)


class SitePoolViewSet(NestedPoolViewSet):
    parent_object = 'sites'


class PoolViewSet(InlineRelatedMixin, ModelViewSet):
    queryset = Pool.objects.all().prefetch_related('type', 'sites', 'sites__pools')
    serializer_class = PoolSerializer
    ordering_fields = ('id', 'name', 'type', 'created_at', 'updated_at')
    filter_fields = ('name', 'type',)
    inline_depth = 1


class PoolTypeViewSet(InlineRelatedMixin, ModelViewSet):
    queryset = PoolType.objects.all()
    serializer_class = PoolTypeSerializer
    ordering_fields = ('id', 'name', 'created_at', 'updated_at')
    filter_fields = ('name',)
    inline_depth = 1


class PoolSiteViewSet(NestedSiteViewSet):
    parent_object = 'pools'
